# Technical Constraints PowerShell 7 Backward Compatability 

## PSMA PowerShell 7+ Support Summary

### **What Works**
- **PowerShell 7+ on Windows Server**: **FULLY SUPPORTED**
- **Execution Context**: Runs under the **FIM Sync Service account** (typically `FIMSynchronizationService` or the account the sync service runs under)
- **PowerShell 7 Features**: All modern PS7+ features work perfectly (ternary operators, parallel processing, chain operators, etc.)
- **Performance**: Excellent - true out-of-process execution with full feature support

### 🔧 **PSMA Behavior**
- **Automatic Detection**: PSMA detects the platform and provides clear error messages when unsupported combinations are attempted
- **Graceful Handling**: Meaningful error messages (see Event Logs or DebugViewer traces (enable Global View)

### 💡 **Recommendation**
- Use **PowerShell 7+** when possible
- **Upgrade to Windows Server 2019+** 

This gives you the best of both worlds - modern PowerShell 7+ features.