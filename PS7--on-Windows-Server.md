# Technical Constraints PowerShell 7 Backward Compatability 

## PSMA PowerShell 7+ Support Summary

### **What Works**
- **PowerShell 7+ on Windows Server**: **FULLY SUPPORTED**
- **Execution Context**: Runs under the **FIM Sync Service account** (typically `FIMSynchronizationService` or the account the sync service runs under)
- **PowerShell 7 Features**: All modern PS7+ features work perfectly (ternary operators, parallel processing, chain operators, etc.)
- **Performance**: Excellent - true out-of-process execution with full feature support

### **What Doesn't Work**
- **PowerShell 7+ with Impersonation on Windows Server**: ❌ **NOT SUPPORTED**
  - If impersonation credentials are provided in the MA configuration the implementation will fallback to Windows PowerShell 5.x and run under the impersonation credentials. **ENSURE your scripts don't contain PowerShell 7 ONLY functions**

### 🔧 **PSMA Behavior**
- **Automatic Detection**: PSMA detects the platform and provides clear error messages when unsupported combinations are attempted
- **Graceful Handling**: Meaningful error messages (see Event Logs or DebugViewer traces (enable Global View)
- **Service Account Execution**: When impersonation isn't used, PowerShell 7+ runs perfectly under the FIM Sync Service account context

### 💡 **Recommendation**
- Use **PowerShell 7+** when possible (runs as sync service account)
- Use **Windows PowerShell 5.x** when impersonation is required
- **Upgrade to Windows Server 2019+** 

This gives you the best of both worlds - modern PowerShell 7+ features when possible, with reliable fallback options for impersonation scenarios.