<!DOCTYPE html>
<html><body>
<h3>Non-Executable Directory Setup</h3>
<span><i>Objective: set up a safe folder to store suspected and non-malicious files to prevent accidental execution.</i></span>
<br><hr>
<table>
<tr><th>Running location</th><th>Command/Steps</th><th>Purpose</th></tr>
<tr><td>[ADM] CMD</td><td>mkdir C:\Users\connor\Malware</td><td>Creates a folder called malware which will be secured</td></tr>
<tr><td>Local Security Policies</td><td>
<ul>
<li>Go to LSC</li>
<li>Navigate to "Application Control Policies" => "AppLocker"</li>
<li>Right click "Executable Rules" and select "Create Default Rules"</li>
</ol>
</td><td></td></tr></table>
<img width="700" height="512" alt="image" src="https://github.com/user-attachments/assets/d1cbfd20-0788-49bf-b271-d50977306ac8" />

<table><tr><td><ol>
<tr><td>[ADM] cmd</td><td>copy c:\windows\system32\calc.exe</td><td></td></tr>
<tr><td>[ADM] cmd</td><td>.\test_calc.exe</td><td></td></tr>
<tr><td>You must do the following on our VM for test_calc to run</td></tr>
<li>Reinstall from Microsoft store</li>
</ul>
</td><td>NA</td></tr>
</table>
<img width="700" height="512" alt="image" src="https://github.com/user-attachments/assets/c6f47972-cc76-4132-8aa8-8cf143ba1eb5" />

<table>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>
<hr><br>
</body></html>
## Overview

Before beginning the process of deep diving into analyzing malware, knowing what is "normal" is required so anything that is abnormal will start to stand out.

In this assignment, you will analyze normal binaries and begin the process of creating your own checklist of what is and isn't normal and some indicators to look for to determine if you need to perform a deeper analysis of any suspicious files.

## Assignment Tasks

### 1. PEStudio Analysis

Use PEStudio to analyze a total of 20 windows files under C:\windows\. Example: analyze 8 .exe files, 8 .dll files, 2 .sys and 2 .mui files.

#### File List for Analysis

| File Type | Location |
|-----------|----------|
| splwow64.exe | C:\Windows\splwow64.exe |
| notepad.exe | C:\Windows\notepad.exe |
| HelpPane.exe | C:\Windows\HelpPane.exe |
| hh.exe | C:\Windows\explorer.exe |
| bfsvc.exe | C:\Windows\bfsvc.exe |
| regedit.exe | C:\Windows\regedit.exe |
| explorer.exe | C:\Windows\explorer.exe |
| winhlp32.exe | C:\Windows\winhlp.exe |
| twain_32.dll | C:\Windows\twain_32.dll |
| dpwsockx.dll | C:\Windows\WinSxS\x86_microsoft-windows-d..directplay4-payload_31bf3856ad364e35_1.0.26100.4202_none_186a372066698d60\dpwsockx.dll |
| ctl3d32.dll | C:\Windows\WinSxS\x86_microsoft-windows-ctl3d32_31bf3856ad364e35_10.0.26100.1_none_6afdf345044fc920\ctl3d32.dll |
| CPFilters.dll | C:\Windows\WinSxS\x86_microsoft-windows-cpfilters_31bf3856ad364e35_10.0.26100.5074_none_77402373d5b138b4\CPFilters.dll |
| mtxoci.dll | C:\Windows\WinSxS\x86_microsoft-windows-com-dtc-oraclesupport_31bf3856ad364e35_10.0.26100.1_none_8e45374c189abc4e\mtxoci.dll |
| XInput9_1_0.dll | C:\Windows\WinSxS\x86_microsoft-windows-directx-xinput_31bf3856ad364e35_10.0.26100.1_none_d3ccd306ee21b0f5\XInput9_1_0.dll |
| cryptsp.dll | C:\Windows\WinSxS\amd64_microsoft-windows-cryptsp-dll_31bf3856ad364e35_10.0.26100.4202_none_c534c547b6c332e0\cryptsp.dll |
| AcRes.dll | C:\Windows\apppatch\AcRes.dll |

#### Analysis Questions

**a. What is the filetype identified?**

**b. What is the entropy of the file?**
Entropy has to do with randomness in a file (in this context). The entropy is generated as a result of the compiled code. Low entropy (in context to malware analysis) is under a value of 7 out of 8. This means the file is not packed (like with UPX) or contains encrypted data.

**c. How many sections are there?**
- What are the names of the sections for each file?
- Which sections can you see human-readable text in? Human-readable means the text contains information you can interpret like version information, IP address, system commands, URLs, text data.

### Section Analysis Results

| File | Sections | Entropy | Human Text |
|------|----------|---------|------------|
| splwow64.exe | .text, fothk, rdata, data, pdata, didat, rsrc, reloc | 6.225, 0.016, 4.575, 0.643, 3.788, 0.069, 6.197, 1.912 | fothk, data, didat, reloc (5978 strings) |
| notepad.exe | .text, fothk, rdata, data, pdata, didat, rsrc, reloc | 6.234, 0.016, 5.553, 1.547, 3.298, 0.252, 9.968, 1.604 | fothk, data, pdata, didat, reloc (7360 strings) |
| HelpPane.exe | .text, fothk, rdata, data, pdata, didat, rsrc, reloc | 6.309, 0.016, 4.856, 3.914, 5.127, 0.098, 2.619, 4.693 | fothk, rdata, data, didat, reloc (11601 strings) |
| hh.exe | .text, fothk, rdata, data, pdata, rsrc, reloc | 3.955, 0.016, 3.926, 0.049, 0.404, 3.588, 0.183 | All sections contain legible text (288 strings) |
| bfsvc.exe | .text, fothk, rdata, data, pdata, rsrc, reloc | 6.046, 0.016, 3.935, 0.147, 2.219, 2.612, 0.225 | fothk, rdata, data, didat, reloc (2453 strings) |
| regedit.exe | .text, fothk, rdata, data, pdata, didat, rsrc, reloc | 6.178, 0.016, 5.078, 0.379, 4.180, 0.143, 5.590, 1.082 | .rsrc and .text sections (11418 strings) |
| explorer.exe | .text, fothk, imrsiv, rdata, data, pdata, didat, rsrc, reloc | 6.378, 0.016, NA, 4.944, 2.864, 6.021, 1.402, 6.232, 4.925 | |
| winhlp32.exe | .text, data, idata, rsrc, reloc | 5.625, 0.240, 4.106, 3.989, 5.493 | .text (41.67%), .rsrc (29.17%), .idata (12.50%) - 216 strings |

### 2. DLL Import Analysis

#### twain_32.dll Functions

| DLL | Functions |
|-----|-----------|
| msvcrt.dll | _chdir, strcpy_s, _getcwd, errno, strcmp, _chdrive, strcat_s, sprintf_s, strcpy_s, _snprintf_s, _purecall, _ltoa, atoi, free, _strnicmp, _vsnwprintf, memcpy_s, remove, _read, _close, _write, _lseek, _sopen, _locking, _vsnprintf, strncmp, _setFileIter, _amsg_exit, _initterm, _lock, malloc, _getdrive, _unlock, _dllonexit, _onexit, _except_handler4_common, memcpy, memset, SetLastError |
| KERNEL32.dll | GetTickCount, GetSystemTimeAsFileTime, QueryPerformanceCounter, TerminateProcess, SetUnhandledExceptionFilter, UnhandledExceptionFilter, Sleep, GetTempPath2A, IsDebuggerPresent, DebugBreak, GetModuleHandleW, GetProcessHeap, GetCurrentProcessId, CreateMutexExW, HeapAlloc, PowerClearRequest, OpenSemaphoreW, WaitForSingleObjectEx, InitOnceComplete, OutputDebugStringW, FormatMessageW, ReleaseMutex, GetCurrentThreadId, WaitForSingleObject, GetModuleHandleExW, ReleaseSemaphore, HeapFree, CreateSemaphoreExW, InitOnceBeginInitialize, PowerSetRequest, GetModuleFileNameA, WriteProfileStringA, GetCurrentProcess, lstrcmpiA, MultiByteToWideChar, lstrlenA, GlobalSize, GetVersion, GetLastError, GlobalFlags, GlobalAlloc, GlobalFree, GlobalLock, GlobalUnlock, PowerCreateRequest, CloseHandle, FindFirstFileA, FindNextFileA, FindClose, GetFileAttributesA, GetSystemDirectoryA, LoadLibraryA, GetWindowsDirectoryA, GetProcAddress, FreeLibrary, GetProfileStringA, GlobalHandle, OpenFile |
| USER32.dll | RegisterWindowMessageA, LoadStringA, SendMessageA, FindWindowA, PeekMessageA, DdeCmpStringHandles, DdeConnect, DdeQueryConvInfo, DdeClientTransaction, DdeDisconnect, DdeGetData, DdeGetLastError, DdeCreateStringHandleA, DdeCreateDataHandle, DdeUninitialize, DdeInitializeA, DdeFreeStringHandle, DispatchMessageA, TranslateMessage, UnhookWindowsHook, CallNextHookEx, EndDialog, DialogBoxParamA, SetFocus, SendDlgItemMessageA, SetWindowsHookA, GetDlgItem, EnableWindow, PostMessageA, IsWindow, CharUpperA, ApphelpCheckExe |
| apphelp.dll | ApphelpCheckExe |
| api-ms-win-eventing-provider-l1-1-0.dll | EventRegister, EventWriteTransfer, EventSetInformation, EventUnregister |

#### dpwsockx.dll Functions

| DLL | Functions |
|-----|-----------|
| api-ms-win-crt-runtime-l1-1-0.dll | _initterm_e, _initterm |
| api-ms-win-crt-private-l1-1-0.dll | __std_type_info_destroy_list, __cxxif, __configure_narrow_argv, __execute_onexit_table, __initialize_narrow_environment, __initialize_onexit_table, __set_filter_dll |
| api-ms-win-crt-private-l1-5-0.dll | _except_handler4_common |
| api-ms-win-crt-string-l1-1-0.dll | memset |
| KERNEL32.dll | UnhandledExceptionFilter, TerminateProcess, GetCurrentProcess, IsDebuggerPresent, InitializeListHead, GetSystemTimeAsFileTime, GetCurrentThreadId, GetCurrentProcessId, QueryPerformanceCounter, SetUnhandledExceptionFilter, IsProcessorFeaturePresent |

#### ctl3d32.dll Functions

| DLL | Functions |
|-----|-----------|
| KERNEL32.dll | GlobalFree, GetModuleHandleA, GetProcAddress, GlobalDeleteAtom, SizeofResource, FindResourceW, InitializeCriticalSection, lstrcmpiW, GetModuleFileNameW, GetEnvironmentVariableW, GetVersion, GlobalAddAtomW, GetSystemDirectoryW, GetWindowsDirectoryW, LeaveCriticalSection, GetProfileStringW, EnterCriticalSection, GlobalAlloc, LoadResource, lstrcmpiW, GetCurrentThreadId, lstrlenW, ReleaseDC |
| USER32.dll | OffsetRect, InflateRect, GetParent, GetWindow, IsWindowEnabled, IsIconic, DefWindowProcW, DefDlgProcW, GetClassInfoW, GetSystemMetrics, GetDC, CharPrevW, MessageBoxA, GetSysColor, InvalidateRect, ScreenToClient, ValidateRect, DrawFocusRect, IntersectRect, GetFocus, DrawTextW, CharNextW, ClientToScreen, GetWindowTextW, ExcludeUpdateRgn, EndPaint, BeginPaint, ShowCaret, MapWindowPoints, HideCaret, GetWindowTextLengthW, GetClientRect, CallWindowProcW, RemovePropW, SetWindowsHookExW, CallNextHookEx, UnhookWindowsHookEx, GetWindowLongW, SendMessageW, IsWindowUnicode, GetClassNameW, SetWindowLongA, SetWindowLongW, SetPropW, GetPropW, GetWindowRect, GetWindowDC, CreateDIBitmap |
| GDI32.dll | PatBlt, SetBkColor, DeleteObject, IntersectClipRect, GetTextExtentPointW, ExtTextOutW, SelectObject, GetDeviceCaps, SetTextColor, DeleteDC, BitBlt, CreateSolidBrush, SetBkMode, CreateCompatibleDC |

#### CPFilters.dll Functions

| DLL | Functions |
|-----|-----------|
| msvcrt.dll | ?length_error@std@@YAXPBD@Z |
| api-ms-win-crt-time-l1-1-0.dll | _time32 |
| api-ms-win-crt-string-l1-1-0.dll | wcspbrk, wcsncmp, memset, wcsnlen, strnlen |
| api-ms-win-crt-runtime-l1-1-0.dll | _initterm_e, _initterm |
| api-ms-win-crt-private-l1-1-0.dll | __initialize_narrow_environment, __initialize_onexit_table, __invalid_parameter_noinfo, __invalid_parameter_noinfo_noreturn, __purecall, __recalloc, __register_onexit_function, __seh_filter_dll, memmove, __wcsicmp, __wcsnicmp, __wtoi, __free, __isupper, __iswdigit, __malloc, __memcpy_s, __rand, __realloc, __srand, __strcat_s, __strncpy_s, __terminate, __tolower, __wccsat_s, __wcsncpy_s, __wcstoul, _current_exception, _current_exception_context, _except_handler4_common, __execute_onexit_table, __cexit, __callnewh, __beginthreadex, __stdio_common_vswscanf, __stdio_common_vswprintf_s, __stdio_common_vsnprintf, __stdio_common_vsnwprintf_s, __std_type_info_destroy_list, __std_exception_destroy, __std_exception_copy, __errno, __endthread, __crt_atexit, __configure_narrow_argv, wcsstr, __std_terminate, _CxxFrameHandler3, wcschr, _CxxThrowException, memcmp, memcpy |
| ntdll.dll | RtlGetPersistedStateLocation |
| ADVAPI32.dll | RegQueryValueExW, RegSetValueExW, RegCreateKeyExW, RegCloseKey, RegEnumKeyExW, RegDeleteKeyW, CryptReleaseContext, CryptGetHashParam, CryptDestroyHash, CryptHashData, CryptCreateHash, CryptAcquireContextW, RegDeleteValueW, RegOpenKeyExW, RegQueryInfoKeyW |
| CRYPT32.dll | CertFreeCertificateChain, CertGetNameStringW, CertVerifyCertificateChainPolicy, CertGetCertificateChain |
| KERNEL32.dll | GlobalUnlock, lstrlenA, FreeEnvironmentStringsA, GetEnvironmentStringsW, GlobalMemoryStatusEx, FreeEnvironmentStringsW, DeviceIoControl, GetDiskFreeSpaceW, GetProcessHeap, HeapFree, HeapAlloc, InitializeSListHead, RaiseException, IsDebuggerPresent, IsProcessorFeaturePresent, TerminateProcess, SetUnhandledExceptionFilter, UnhandledExceptionFilter, WaitForSingleObjectEx, InitializeCriticalSectionAndSpinCount, QueryPerformanceCounter, CreateFileW, GetModuleHandleExW, GetTickCount64, LocalFree, GetSystemFirmwareTable, SystemTimeToFileTime, GetLocalTime, WideCharToMultiByte, GetSystemTimeAsFileTime, CompareFileTime, lstrcmpiW, SetThreadPriority, SizeofResource, SetEvent, GetCurrentThreadId, ResetEvent, CreateEventW, lstrcmpiW, MultiByteToWideChar, GetModuleFileNameA, DisableThreadLibraryCalls, LoadLibraryExW, GetModuleHandleW, CloseHandle, GetCurrentThread, RaiseFailFastException, GetLastError, ResumeThread, GetModuleFileNameW, GetCurrentProcess, VirtualProtect, GetCurrentProcessId, DeleteCriticalSection, EncodeSystemPointer, OutputDebugStringW, Sleep, DecodeSystemPointer, InitializeCriticalSection, LeaveCriticalSection, EnterCriticalSection, FreeLibrary, GetProcAddress, LoadLibraryW, WaitForSingleObject, WaitForMultipleObjects, ExpandEnvironmentStringsW, GetGeoInfoA, FindResourceExW, LoadResource, GetModuleHandleA, CreateThread, CompareStringW, WriteFile, DebugBreak, ReadFile, lstrlenW, SetFilePointer, GlobalAlloc, GlobalFree, GetTickCount, GetFileSize, GlobalLock, CoInitializeEx |
| ole32.dll | CoFreeUnusedLibraries, CoUninitialize, CoTaskMemAlloc, CoTaskMemFree, CoCreateInstance, PropVariantClear, CoCreateGuid, PropVariantCopy, CoTaskMemRealloc, CoFileTimeNow, CLSIDFromString, StringFromGUID2 |
| OLEAUT32.dll | 277 (VarUI4FromStr), 6 (SysFreeString), 12 (VariantChangeType), 9 (VariantClear), 2 (SysAllocString), 4 (SysAllocStringLen), 7 (SysStringLen), 314 (VarBstrCmp), 313, 150 (SysAllocStringByteLen), 149 (SysStringByteLen), 23 (SafeArrayAccessData), 24 (SafeArrayUnaccessData), 20 (SafeArrayGetLBound), 19 (SafeArrayGetUBound), 16 (SafeArrayDestroy), 15 (SafeArrayCreate), 8 (BSTR_UserUnmarshal), 10 (VariantCopy) |
| SLC.dll | SLGetWindowsInformationDWORD |
| USER32.dll | CharNextW, UnregisterClassA |
| WINMM.dll | timeGetTime |
| WINTRUST.dll | CryptCATCatalogInfoFromContext, WinVerifyTrust, WTHelperProvDataFromStateData |
| MFPlat.DLL | MFCreateCollection |
| WS2_32.dll | 8 (htonl) |

#### mtxoci.dll Functions

| DLL | Functions |
|-----|-----------|
| api-ms-win-core-com-l1-1-0.dll | CoTaskMemAlloc, CoTaskMemFree, StringFromGUID2, CoCreateInstance, CoGetObjectContext |
| api-ms-win-core-synch-l1-1-0.dll | InitializeCriticalSectionAndSpinCount, WaitForSingleObjectEx, EnterCriticalSection, SetEvent, WaitForSingleObject, ResetEvent, LeaveCriticalSection, CreateEventW, DeleteCriticalSection |
| RPCRT4.dll | UuidCreate, RpcStringFreeA, UuidToStringA |
| api-ms-win-core-synch-l1-2-0.dll | Sleep |
| api-ms-win-core-errorhandling-l1-1-0.dll | UnhandledExceptionFilter, GetLastError, SetUnhandledExceptionFilter |
| api-ms-win-core-sysinfo-l1-1-0.dll | GetLocalTime, GetSystemTimeAsFileTime, GetSystemDirectoryA, GetTickCount, GetSystemWindowsDirectoryA |
| api-ms-win-core-handle-l1-1-0.dll | CloseHandle |
| api-ms-win-core-debug-l1-1-0.dll | DebugBreak, OutputDebugStringW, OutputDebugStringA, IsDebuggerPresent |
| api-ms-win-core-libraryloader-l1-2-0.dll | LoadStringW, GetModuleFileNameW, FindResourceExW, LoadLibraryW, GetModuleHandleW, LockResource, LoadResource, GetProcAddress, FreeLibrary, LoadLibraryExA |
| api-ms-win-core-registry-l1-1-0.dll | RegOpenKeyExW, RegQueryValueExA, RegCloseKey, RegOpenKeyExA, RegCreateKeyExA, RegSetValueExA, RegSetValueExW, RegQueryValueExW |
| api-ms-win-core-processenvironment-l1-1-0.dll | GetCommandLineA, ExpandEnvironmentStringsA, ExpandEnvironmentStringsW |
| api-ms-win-core-processthreads-l1-1-0.dll | OpenProcessToken, GetExitCodeProcess, TlsAlloc, GetCurrentThreadId, ExitThread, CreateProcessW, TlsFree, TerminateThread, GetCurrentProcess, GetCurrentProcessId, TlsGetValue, TerminateProcess |
| api-ms-win-core-heap-l1-1-0.dll | HeapAlloc, HeapFree, GetProcessHeap |
| msvcrt.dll | _dllonexit, _unlock, _lock, _initterm, _except_handler4_common, _XcptFilter, _onexit, free, _beginthreadex, malloc, printf, strchr, _vsnprintf, _callnewh, _purecall, _CxxFrameHandler3, ?terminate@@YAXXZ, ??1type_info@@UAE@XZ, CxxThrowException, _local_unwind4, memcpy, _amsg_exit, _vsnwprintf, _wcsicmp, _strnicmp, _fopen, fflush, fclose, fprintf, fwprintf, wcschr, _waccess, ??1exception@@UAE@XZ, ??0exception@@QAE@ABQBD@Z, ??0exception@@QAE@ABV0@@Z, ?what@exception@@UBEPBDXZ, _wfopen, memset |
| ntdll.dll | RtlReportException, RtlCaptureContext |
| api-ms-win-core-profile-l1-1-0.dll | QueryPerformanceCounter |
| api-ms-win-core-file-l1-1-0.dll | FindClose, FindFirstFileW, GetFullPathNameW, FindNextFileW, DeleteFileW, CreateDirectoryW, CreateFileW, SetFileAttributesW |
| api-ms-win-core-psapi-l1-1-0.dll | QueryFullProcessImageNameW |
| api-ms-win-core-string-l1-1-0.dll | MultiByteToWideChar |
| api-ms-win-core-version-l1-1-0.dll | VerQueryValueW |
| api-ms-win-core-localization-l1-2-0.dll | FormatMessageW |
| api-ms-win-core-heap-l2-1-0.dll | LocalAlloc, LocalFree |
| api-ms-win-core-security-base-l1-1-0.dll | GetTokenInformation |
| api-ms-win-core-delayload-l1-1-1.dll | ResolveDelayLoadedAPI, DelayLoadFailureHook |
| KERNEL32.dll | UnregisterWaitEx, QueueUserWorkItem |
| advapi32.dll | ReportEventA, DeregisterEventSource, ReportEventW, RegisterEventSourceW, RegisterEventSourceA |

#### XInput9_1_0.dll Functions

| DLL | Functions |
|-----|-----------|
| msvcrt.dll | _except_handler4_common, _XcptFilter, _initterm, malloc, free, _amsg_exit |
| KERNEL32.dll | LoadLibraryExW, TerminateProcess, GetCurrentProcess, SetUnhandledExceptionFilter, UnhandledExceptionFilter, GetTickCount, GetSystemTimeAsFileTime, GetCurrentThreadId, GetCurrentProcessId, QueryPerformanceCounter, Sleep, FreeLibrary, GetProcAddress |

#### cryptsp.dll Functions

| DLL | Functions |
|-----|-----------|
| ntdll.dll | RtlFreeUnicodeString, RtlQuerySystemInformation, RtlInitUnicodeString, RtlGetLastWin32Error, RtlHandleNtStatus, memcove, vsnwprintf, RtlCaptureMemory, RtlCaptureContext, RtlFreeHeap, RtlAllocateHeap, RtlGetCurrentPeb, RtlGetCurrentUmsThread, RtlGetCurrentProcess, EtwGetTraceEnableInfo, RtlFreeAnsiString, RtlUnicodeStringToInteger, RtlQueryPerformanceFrequency, strrchr_s, RtlLengthSidAsUnicodeString, RtlOpenCurrentUser, RtlGetTraceLoggerHandle, NtClose, RtlGetCurrentPeb, RtlftInitUnicodeString, RtlInitAnsiString, RtlFreeUnicodeString, RtlGetTraceLoggerHandle, RtlGetAnsi, memcpy |
| api-ms-win-core-libraryloader-l1-2-0.dll | DisableThreadLibraryCalls, GetProcAddress, GetModuleHandleW, GetModuleFileNameW, LoadLibraryExA |
| api-ms-win-core-registry-l1-1-0.dll | RegQueryInfoKeyA, RegOpenKeyExW, RegSetValueExA, RegDeleteKeyA, RegCreateKeyExA, RegEnumKeyExA, RegQueryValueA, RegQueryValueExW, RegCreateKeyExA, RegOpenKeyA, RegOpenKeyExA, RegEnumKeyExA, RegDeleteValueA, RegCloseKey, RegEnumValueA |
| api-ms-win-core-processenvironment-l1-1-0.dll | SearchPathW, ExpandEnvironmentStringsA |
| api-ms-win-core-heap-l1-1-0.dll | HeapFree, HeapAlloc, GetProcessHeap |
| api-ms-win-core-errorhandling-l1-1-0.dll | GetLastError, SetLastError |
| api-ms-win-core-eventing-provider-l1-1-0.dll | EventWriteTransfer, EventRegister, EventUnregister, EventSetInformation |
| api-ms-win-core-com-l1-1-0.dll | LocalAlloc, LocalFree |
| api-ms-win-core-memory-l1-1-4.dll | MapViewOfFile, UnmapViewOfFile |
| api-ms-win-core-memory-l1-1-1.dll | CreateFileMappingW, CloseHandle, GetFileSize |
| api-ms-win-core-file-l1-1-0.dll | CreateFileW, GetFileType |
| api-ms-win-core-synch-l1-1-0.dll | ReleaseSRWLockExclusive, AcquireSRWLockExclusive, InitializeSRWLock, CreateEventA |
| api-ms-win-core-synch-l1-2-0.dll | InitOnceExecuteOnce |
| api-ms-win-core-processthreads-l1-1-0.dll | GetProcessTimes, GetCurrentProcess, GetCurrentProcessId |
| api-ms-win-core-datetime-l1-1-1.dll | GetTimeFormatEx, GetDateFormatEx |
| api-ms-win-core-threadpool-l1-2-0.dll | CreateThreadpoolWork, WaitForThreadpoolWorkCallbacks, SetThreadpoolWait, CloseThreadpoolWork |
| api-ms-win-core-sysinfo-l1-1-0.dll | GetSystemTimeAsFileTime, GetTickCount64 |
| api-ms-win-core-timezone-l1-1-0.dll | FileTimeToSystemTime |
| api-ms-win-core-delayload-l1-1-1.dll | ResolveDelayLoadedAPI, DelayLoadFailureHook |
| bcrypt.dll | BCryptFinishHash, BCryptHashData, BCryptCreateHash, BCryptGetProperty, BCryptDestroyHash, BCryptOpenAlgorithmProvider, BCryptCloseAlgorithmProvider, BCryptVerifySignature, BCryptImportKeyPair, BCryptHash, BCryptGenerateSymmetricKey, BCryptCreateHash, BCryptGetProperty, BCryptOpenAlgorithmProvider, BCryptSetProperty |
| crypt32.dll | SystemFunction036, SystemFunction005 |
| ntdll.dll | LdrGetProcedureAddress |
| api-ms-win-service-private-l1-1-1.dll | I_QueryTagInformation |

### 3. Import Hash (ImpHash) Analysis

**b. What is the imphash of each file?**

**i. Do any of the 10 files contain similar imphashes?** (Even though a program may perform different tasks, it could still import the same set of DLLs and functions. For example, using the curl command to download a file, but downloads from a different directory. In this case, the hash will be different, but the imphash would be the same. That means the files have some common characteristics and are likely from the same threat actor.)

| Program | ImpHash |
|---------|---------|
| twain_32.dll | DDB14E5FC95C0690491E1745B60B6EFE |
| dpwsockx.dll | 5EC8C4D23ACAE27007A93578ECDA7238 |
| ctl3d32.dll | 5CD639660424992A53B746AA2B3DCC2F |
| CPFilters.dll | 52856431F14ACE743053DBE69DB549FF |
| mtxoci.dll | 00AA7DCFB70705DFB676964E2D4B6904 |
| XInput9_1_0.dll | 44E2B893A62AAA024C4466BA6E435A89 |
| cryptsp.dll | 7E89CA9710A54D9BBFA393BA48310876 |
| AcRes.dll | N/A |

### 4. DLL Export Analysis

**3. Do any of the DLLs have exports?**

| DLL File | Exports |
|----------|---------|
| twain_32.dll | AboutDigPROC, DSM Entry, InfoHook, WGDigProc |
| dpwsockx.dll | DllMain |
| ctl3d32.dll | BtnWndProc3d, ComboWndProc3d, Ctl3dAutoSubclass, Ctl3dAutoSubclassEx, Ctl3dColorChange, Ctl3dCtlColor, Ctl3dCtlColorEx, Ctl3dDlgFramePaint, Ctl3dDlgProc, Ctl3dEnabled, Ctl3dGetVer, Ctl3dIsAutoSubclass, Ctl3dRegister, Ctl3dSubclassCltEx, Ctl3dSubclassDlg, Ctl3dSubclassDlgEx, Ctl3dUnAutoSubclass, Ctl3dUnregister, Ctl3dUnsubclassCtl, Ctl3dWinIniChange, EditWndProc3d, ListWndProc3d, StaticWndProc3d |
| CPFilters.dll | DLLCanUnloadNow, DLLGetClassObject, DLLRegisterServer, DLLUnregisterServer, UpdatePlayready |
| mtxoci.dll | DllRegisterServer, DllUnregisterServer, Enlist, GetXaSwitch, MTxOciGetVersion, MTxOciInit, MTxOciRegisterCursor, MTxolog, obindps, obndra, obndrn, obndrv, obreak, ocan, oclose, occf, ocom, ocon, odefin, odefinps, odescr, odessp, oerhms, oermsg, oexfet, oexn, ofen, ofetch, oparse, opinit, orol, oseppi |
| XInput9_1_0.dll | DLLMain, XInputGetCapabillities, XInputGetDSoundAudioDeviceGuids, XInputsGetState, XInputSetState |
| cryptsp.dll | CheckSignatureInFile, CryptAcquireContextA, CryptAcquireContextW, CryptCreateHash, CryptCreateHash, CryptDestroyKey, CryptDestroyHash, CryptDestroyKey, CryptDuplicateKey, CryptExport, CryptExportProviderTypesA, CryptGetHashParam, CryptGetProvParam, CryptGetUserKey, CryptGenRandom, CryptGetDefaultProviderA, CryptGetDefaultProviderW, CryptGetHashParam, CryptGetKeyParam, CryptGetProvParam, CryptHashData, CryptHashSessionKey, CryptImportKey, CryptReleaseContext, CryptSetKeyParam, CryptSetProvParam, CryptSetProviderA, CryptSetProviderExA, CryptSetProviderExW, CryptSetProviderW, CryptSignHashA, CryptVerifySignatureA, CryptVerifySignatureW, SystemFunction007, SystemFunction006, SystemFunction008, SystemFunction009, SystemFunction010, SystemFunction011, SystemFunction012, SystemFunction013, SystemFunction014, SystemFunction015, SystemFunction016, SystemFunction017, SystemFunction018, SystemFunction019, SystemFunction020, SystemFunction021, SystemFunction022, SystemFunction023, SystemFunction024, SystemFunction025, SystemFunction026, SystemFunction027, SystemFunction028, SystemFunction029, SystemFunction030, SystemFunction031, SystemFunction032, SystemFunction033, SystemFunction034, SystemFunction035 |
| AcRes.dll | N/a |

### 5. Digital Signature Verification

**4. Run sigcheck on each file and provide whether each is verified.**

| File | Command | Status | Details |
|------|---------|--------|---------|
| dpwsockx.dll | `sigcheck C:\Windows\WinSxS\x86_microsoft-windows-d..directplay4-payload_31bf3856ad364e35_1.0.26100.4202_none_186a372066698d60\dpwsockx.dll` | Verified: Signed | Signing date: 12:09 PM 5/10/2025<br>Publisher: Microsoft Windows<br>Company: Microsoft Corporation<br>Description: DirectPlay Stub<br>Product: Microsoft Windows Operating System<br>Prod version: 10.0.26100.4202<br>File version: 10.0.26100.4202 (WinBuild.160101.0800)<br>MachineType: 32-bit |
| ctl3d32.dll | `sigcheck C:\Windows\WinSxS\x86_microsoft-windows-ctl3d32_31bf3856ad364e35_10.0.26100.1_none_6afdf345044fc920\ctl3d32.dll` | Verified: Signed | Signing date: 2:52 PM 9/5/2024<br>Publisher: Microsoft Windows<br>Company: Microsoft Corporation<br>Description: Ctl3D 3D Windows Controls<br>Product: 3D Windows Controls<br>Prod version: 2,31,0,0<br>File version: 2.31.000<br>MachineType: 32-bit |
| CPFilters.dll | `sigcheck C:\Windows\WinSxS\x86_microsoft-windows-cpfilters_31bf3856ad364e35_10.0.26100.5074_none_77402373d5b138b4\CPFilters.dll` | No matching files were found | |
| mtxoci.dll | `sigcheck C:\Windows\WinSxS\x86_microsoft-windows-com-dtc-oraclesupport_31bf3856ad364e35_10.0.26100.1_none_8e45374c189abc4e\mtxoci.dll` | Verified: Signed | Signing date: 3:30 PM 9/5/2024<br>Publisher: Microsoft Windows<br>Company: Microsoft Corporation<br>Description: Microsoft Distributed Transaction Coordinator Database Support DLL for Oracle<br>Product: Microsoft Windows Operating System<br>Prod version: 10.0.26100.1<br>File version: 2001.12.10901.16384 (WinBuild.160101.0800)<br>MachineType: 32-bit |
| XInput9_1_0.dll | `sigcheck C:\Windows\WinSxS\x86_microsoft-windows-directx-xinput_31bf3856ad364e35_10.0.26100.1_none_d3ccd306ee21b0f5\XInput9_1_0.dll` | Verified: Signed | Signing date: 3:16 PM 9/5/2024<br>Publisher: Microsoft Windows<br>Company: Microsoft Corporation<br>Description: Microsoft DirectInput<br>Product: Microsoft Windows Operating System<br>Prod version: 10.0.26100.1<br>File version: 10.0.26100.1 (WinBuild.160101.0800)<br>MachineType: 32-bit |
| cryptsp.dll | `sigcheck C:\Windows\WinSxS\amd64_microsoft-windows-cryptsp-dll_31bf3856ad364e35_10.0.26100.4202_none_c534c547b6c332e0\cryptsp.dll` | Verified: Signed | Signing date: 1:46 PM 5/23/2025<br>Publisher: Microsoft Windows<br>Company: Microsoft Corporation<br>Description: Cryptographic Service Provider API<br>Product: Microsoft Windows Operating System<br>Prod version: 10.0.26100.4202<br>File version: 10.0.26100.4202 (WinBuild.160101.0800)<br>MachineType: 64-bit |
| AcRes.dll | `sigcheck C:\Windows\apppatch\AcRes.dll` | Verified: Signed | Signing date: 1:49 PM 5/23/2025<br>Publisher: Microsoft Windows<br>Company: Microsoft Corporation<br>Description: Application Compatibility Resource File<br>Product: Microsoft Windows Operating System<br>Prod version: 10.0.26100.4202<br>File version: 10.0.26100.4202 (WinBuild.160101.0800)<br>MachineType: 64-bit |
| twain_32.dll | `sigcheck C:\Windows\twain_32.dll` | Verified: Signed | Signing date: 3:08 PM 9/5/2024<br>Publisher: Microsoft Windows<br>Company: Twain Working Group<br>Description: Twain_32 Source Manager (Image Acquisition Interface)<br>Product: Twain_32 Source Manager<br>Prod version: 1,7,1,0<br>File version: 1,7,1,3<br>MachineType: 32-bit |

### 6. Hash Analysis with CYMRU

**5. Using the MD5 returned by PEStudio, check if the file appears as malicious and respond if the file is Positive or Negative for a match using the CYMRU Hash Registry (https://hash.cymru.com/). Positive will return a value of 127.0.0.2**

#### Commands and Results

| File | SHA256 Hash | CYMRU Result |
|------|-------------|--------------|
| twain_32.dll | 3c1d579b401a9a719963d2a5c42def87cd3b661ba48aba5dcdc3fc9019b382c3 | Unspecified Error |
| dpwsockx.dll | 0a89b5a50312dc08832f53b75034b4c702bff96618ff02f643f8ebd1ac5244dd | Unspecified Error |
| ctl3d32.dll | 94ef91b4c7864bd1ecc0db099e58298708bc5d22da40132ebb1c17feb4675964 | Unspecified Error |
| CPFilters.dll | a9517cb2c787aa85e6b5a2f4096f9c0c3a513560b0297e634c087b1a0b8e19a0 | Unspecified Error |
| mtxoci.dll | a95b190e70089a6ac92a136540a2ddbc16beeea2898f77ddaee7026a14f86c09 | Unspecified Error |
| XInput9_1_0.dll | e1ab54ddbfffcf7b8f44327611b69f57d73a0978a69981cf426b9686c76ef1bb | Unspecified Error |
| cryptsp.dll | 4dbb879750a6a0538e44966a5b54c8be4cd71713bc6089cfc3c3137c0e78df8d | Unspecified Error |
| AcRes.dll | c4c90f8ccbbb4ccda032252d20b3fe7e35737d9bb6098b0f7ad93ee4edb66c9e | Unspecified Error |

**6. Using the nslookup tool: nslookup MD5.hash.cymru.com**

**7. Run this command to see what a positive result looks like:**
`nslookup 8a62d103168974fba9c61edab336038c.hash.cymru.com`