# Boot Diagnostics in Terraform for Azure Virtual Machines

**Boot Diagnostics** is a feature in Azure that helps capture logs and screenshots during the boot process of a Virtual Machine (VM). This is particularly useful when diagnosing issues where the VM may not be reachable via remote access, such as SSH or RDP.

In Terraform, the `boot_diagnostics` block allows you to configure boot diagnostics for Azure VMs, providing either a managed storage account or specifying an existing storage account URI.

#### Configuration Example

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