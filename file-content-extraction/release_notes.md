#### The following security fixes have been made to the File Content Extraction connector in version 1.4.0:

- Fixed a formula injection issue in the Create XLSX File as Attachment From JSON Data action. JSON values beginning
  with =, for example =1+1 or =HYPERLINK(...), were converted into executable formulas in the XLSX file. Such values are
  now stored as plain text, and URL-like values are no longer converted into live hyperlinks.
- Fixed a path traversal issue in the Create XLSX File as Attachment From JSON Data action. A File Name value
  containing ../ sequences or an absolute path could write the XLSX file outside the /tmp directory. The file path is
  now validated before the file is written.
- Fixed a file path validation issue that accepted paths outside the allowed directory when their names began with the
  same characters, for example /tmp-abc when /tmp is the allowed directory. Paths are now compared by directory rather
  than character by character.
- Fixed a man-in-the-middle vulnerability in the Apache Tika server JAR download. The download now verifies TLS
  certificates, and the JAR’s MD5 checksum is checked against the official Apache Tika 2.9.4 checksum before the JAR
  runs. The connector now stores the verified JAR at
  /opt/cyops/configs/integrations/external_dependencies/tika-server.jar and uses it, instead of downloading the JAR over
  plain HTTP into the /tmp directory.
