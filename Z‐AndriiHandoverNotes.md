# Boot Diagnostics in Terraform for Azure Virtual Machines

**Boot Diagnostics** is a feature in Azure that helps capture logs and screenshots during the boot process of a Virtual Machine (VM). This is particularly useful when diagnosing issues where the VM may not be reachable via remote access, such as SSH or RDP.

In Terraform, the `boot_diagnostics` block allows you to configure boot diagnostics for Azure VMs, providing either a managed storage account or specifying an existing storage account URI.

#### Configuration

You can enable boot diagnostics in Terraform for an Azure VM with a managed storage account using the following configuration:

```hcl
boot_diagnostics {
  storage_account_uri = null
}
```
These changes can be found in any VM related terraform script such as `templates/workspace_services/guacamole/user_resources/guacamole-azure-linuxvm` and 
`templates/workspace_services/guacamole/user_resources/guacamole-azure-windowsvm`.

By setting `storage_account_uri = null`, Terraform instructs Azure to use a managed storage account, meaning the platform automatically handles the storage for diagnostic data. You don’t need to create or manage a separate storage account.

#### Utilising Boot Diagnostics

Once enabled, Boot Diagnostics gathers essential boot-time information, such as:

- **Console Logs**: Captures diagnostic messages from the VM's operating system during the boot process.
- **Screenshots**: Provides graphical screenshots of the VM, which are particularly useful for diagnosing issues with GUI-based systems.

This information is accessible via the Azure Portal, where it can be viewed to troubleshoot problems with VM startup or connectivity.

#### Benefits of Boot Diagnostics

1. **Enhanced Troubleshooting**: When a VM becomes unresponsive or fails to start, Boot Diagnostics offers insight into where the issue lies, whether at the operating system level or a misconfiguration during startup.
   
2. **Minimal Management Overhead**: By using a managed storage account (via `storage_account_uri = null`), you avoid the need to provision and maintain a separate storage account for diagnostics data.

3. **Supports Both Windows and Linux**: Boot Diagnostics captures relevant information regardless of the operating system, making it a versatile feature for various workloads.

4. **Non-Intrusive**: As the diagnostics data is collected during the boot process, it does not interfere with the running VM or its performance post-boot.

Boot Diagnostics can be an essential tool for ensuring smooth operations in production environments, offering critical insights when things go wrong during the boot phase.


# Encryption at Host for Azure Virtual Machines

**Encryption at Host** is an advanced security feature that ensures your data is encrypted before it is stored on the underlying hardware that hosts your Azure Virtual Machines (VMs). This feature provides an extra layer of protection, ensuring that both data-at-rest and data-in-use are encrypted without compromising performance.

In Terraform, enabling **Encryption at Host** for an Azure VM is straightforward using the `encryption_at_host_enabled` argument in the VM configuration.

#### Configuration Example

To enable **Encryption at Host** for a VM in Terraform, you would use the following configuration:

```hcl
resource "azurerm_virtual_machine" "example" {
  # Other VM configurations...

  encryption_at_host_enabled = true
}
```

Setting `encryption_at_host_enabled = true` ensures that all data is encrypted at the host level, with no need for additional storage account configurations or management.

#### Utilising Encryption at Host

When **Encryption at Host** is enabled, all VM disks—both operating system and data disks—are encrypted by Azure. This ensures that data is protected throughout the entire lifecycle of the VM, providing security at the hardware level. Encryption is handled automatically by the platform, and the process is completely transparent to users.

You can check if the VM supports **Encryption at Host** by looking at the VM size and region, as not all VM types and locations support this feature.

#### Benefits of Encryption at Host

1. **Enhanced Data Security**: Data is encrypted before it is written to the host's physical storage, ensuring that it remains protected from physical threats, such as unauthorised access to the hardware itself.

2. **Compliance**: Many industries have strict compliance requirements around data encryption. **Encryption at Host** helps meet those standards by ensuring data is encrypted throughout its lifecycle, from processing to storage.

3. **No Performance Impact**: As encryption is handled by Azure's infrastructure, there is no noticeable performance degradation on the VM workloads. The encryption is performed at the host level without impacting VM operations.

4. **No Extra Management Overhead**: Enabling **Encryption at Host** requires no additional management, and the encryption keys are managed automatically by Azure, removing the need for you to maintain or rotate keys.

#### When to Use Encryption at Host

This feature is particularly useful in scenarios where data protection is paramount, such as:

- Workloads handling sensitive information.
- Organisations with strict regulatory or compliance needs.
- Environments where enhanced security is necessary, without the overhead of managing custom encryption keys.

By enabling **Encryption at Host** in Terraform with a simple configuration, you can easily enhance the security posture of your Azure VMs while maintaining operational efficiency.


# Encryption at Host for Azure Virtual Machines with Custom Managed Keys

In case we wish to keep the encryption keys history and better control over them, we can utilise Key Vault Keys along with Disk Encryption Set.

In theory this is the set of steps.
1. Create the Key Vault and Key 

```hcl
# Azure Key Vault

resource "azurerm_key_vault" "key_vault" {
  name                        = "workspace-kv"
  location                    = var.region
  resource_group_name         = azurerm_resource_group.rg.name
  sku_name                    = "standard"
  tenant_id                   = data.azurerm_client_config.current.tenant_id
  soft_delete_enabled         = true
  purge_protection_enabled    = true

  access_policy {
    tenant_id = data.azurerm_client_config.current.tenant_id
    object_id = data.azurerm_client_config.current.object_id

    key_permissions = [
      "Get",
      "List",
      "Create",
      "Update",
      "Delete",
      "Recover",
      "Backup",
      "Restore",
    ]

    secret_permissions = [
      "Get",
      "List",
      "Set",
      "Delete",
      "Recover",
      "Backup",
      "Restore",
    ]
  }
}

data "azurerm_client_config" "current" {}

# KV Encryption Key Key

resource "azurerm_key_vault_key" "encryption_key" {
  name         = "disk-encryption-key"
  key_vault_id = azurerm_key_vault.key_vault.id
  key_type     = "RSA"
  key_size     = 2048

  lifecycle {
    prevent_destroy = true
  }
}
```

2. Create Disk Encryption Set and assign RBAC Role for Disk Encryption
The Disk Encryption Set will use the key stored in Key Vault for encrypting the disks.
Azure RBAC role must be assigned to allow the Disk Encryption Set access to the Key Vault.

```hcl

# Disk Encryption Set

resource "azurerm_disk_encryption_set" "des" {
  name                = "workspace-des"
  location            = var.region
  resource_group_name = azurerm_resource_group.rg.name
  key_vault_id        = azurerm_key_vault.key_vault.id
  key_vault_key_id    = azurerm_key_vault_key.encryption_key.id

  identity {
    type = "SystemAssigned"
  }
}

# Role Assignment for Disk Encryption Set

resource "azurerm_role_assignment" "key_vault_role" {
  scope                = azurerm_key_vault.key_vault.id
  role_definition_name = "Contributor"
  principal_id         = azurerm_disk_encryption_set.des.identity[0].principal_id

  depends_on = [
    azurerm_disk_encryption_set.des
  ]
}

```

3. Create VM with CMK

The VM is created with disk encryption at the host, using the Disk Encryption Set for both the OS and data disks.

```hcl

# Virtual Network
resource "azurerm_virtual_network" "vnet" {
  name                = "workspace-vnet"
  location            = var.region
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.2.3.0/24"]

  subnet {
    name           = "${lower(var.virtual_machine_name)}-subnet"
    address_prefix = "10.2.3.0/24"
  }
}

# Public IP Address
resource "azurerm_public_ip" "public_ip" {
  name                = "workspace-ip"
  location            = var.region
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Dynamic"
  sku                 = "Basic"
}

# Network Interface
resource "azurerm_network_interface" "nic" {
  name                = "workspace-nic"
  location            = var.region
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_virtual_network.vnet.subnet[0].id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.public_ip.id
  }
}

# Virtual Machine
resource "azurerm_virtual_machine" "vm" {
  name                  = var.virtual_machine_name
  location              = var.region
  resource_group_name   = azurerm_resource_group.rg.name
  network_interface_ids = [azurerm_network_interface.nic.id]
  vm_size               = var.vm_size

  os_profile {
    computer_name  = var.virtual_machine_name
    admin_username = "adminUserIsTest"
    admin_password = "penpineapplepen"
  }

  os_profile_windows_config {}

  security_profile {
    encryption_at_host_enabled = true
  }

  storage_os_disk {
    name              = "${var.virtual_machine_name}-osdisk"
    caching           = "ReadWrite"
    create_option     = "FromImage"
    managed_disk_type = "Premium_LRS"

    disk_encryption_set_id = azurerm_disk_encryption_set.des.id
  }

  storage_data_disk {
    name              = "workspace-vm01-datadisk1"
    lun               = 0
    caching           = "ReadWrite"
    create_option     = "Empty"
    disk_size_gb      = 128
    managed_disk_type = "Premium_LRS"

    disk_encryption_set_id = azurerm_disk_encryption_set.des.id
  }

  storage_image_reference {
    publisher = "MicrosoftWindowsServer"
    offer     = "WindowsServer"
    sku       = "2019-Datacenter"
    version   = "latest"
  }

  depends_on = [
    azurerm_role_assignment.key_vault_role
  ]
}

```