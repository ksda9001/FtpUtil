# FtpUtil — Java FTP utility source

[中文](./README.md) · **English**

This repository preserves a Java FTP helper source file based on Apache Commons Net for application file-transfer tasks.

## Source capabilities

- Create an FTPClient and read remote file streams;
- enumerate directories, create nested directories, upload and delete files;
- disconnect and calculate stream lengths;
- build XML input streams from maps and other data using dom4j.

## Integration status

[FtpUtil.java](FtpUtil.java) currently declares the public class `FtpUtils`, so a matching Java filename is required. It references Apache Commons Net, dom4j, Log4j and other components, and contains duplicate or unresolved imports (such as `java.util.Mao` and `FTPReplay`). There is no Maven/Gradle manifest, automated test, or runnable entry point. Treat it as a historical source snippet rather than a ready-to-install library.

To integrate it, first reconcile dependencies, package names and compilation problems, then verify error handling and connection/stream cleanup against an authorized isolated FTP test server. Traditional FTP does not encrypt transport. Do not hard-code production credentials, business files or server details into examples, and do not test delete operations against live data.

No independent license file was found.
