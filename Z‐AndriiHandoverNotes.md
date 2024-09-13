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