# Requirements
This document describes how to copy pathology reports and CA125 plots to the server using the `rsync` command. In order for this command to work `rsync` needs to be installed on both the local computer and the remote server. By default Rsync is pre-installed on OS X and should also be pre-installed on CentOS 7. If it is not installed on CentOS 7, then it can be installed via Yum using the following command.
```
$ sudo yum install rsync
```

# Adding Pathology Reports to cBioPortal

Within cBioPortal pathology reports can be added for display within the patient and sample view pages. As part of the automated deployment process, cBioPortal is configured to use pathology reports that are stored internally on the server. Once a pathology report file has been copied to the server in the appropriate location, cBioPortal will automatically detect the added pathology report and display it for the corresponding study sample.

## Expected naming convention

The application expects that all pathology report files follow a specific naming convention. This is `studyId.patientId.sampleId.pdf`. For example, given that the sample study with id `study_es_0` has been imported into cBioPortal and contains a patient with the id `TCGA-A1-A0SD` which has an associated sample with the id `TCGA-A1-A0SD-01`, then it would be expected that the pathology report file for this sample is named `study_es_0.TCGA-A1-A0SD.TCGA-A1-A0SD-01.pdf`.

## Copying pathology reports to the server
When displaying the patients and samples of a study, cBioPortal looks for pathology reports internally on the server within the `internal_path_report_root` that is specified within the extra variables YML file as part of deployment and then gets automatically added to the portal configuration. To add pathology reports to cBioPortal the PDF files need to follow the expected naming convention described above and then be copied to the path defined as the `internal_path_report_root`. Once the pathology reports get copied to this location they will be automatically detected by cBioPortal and displayed within the patient and sample view pages.

To copy a set of pathology reports from a Linux based or OS X computer to the remote server the `rsync` command can be used. This command can be used to transfer files between two computers and is able to detect changes within existing files so that only new or modified files are transferred. Assuming that there are the following pathology report files within a local directory `Desktop/pathology_reports/` on a local computer
```
study_es_0.TCGA-A1-A0SD.TCGA-A1-A0SD-01.pdf
study_es_0.TCGA-A1-A0SE.TCGA-A1-A0SE-01.pdf
study_es_0.TCGA-A1-A0SF.TCGA-A1-A0SF-01.pdf
study_es_0.TCGA-A1-A0SG.TCGA-A1-A0SG-01.pdf
```
and the `internal_path_report_root` on the server has been defined as `/home/devel/pathology_reports`, then the following Rsync command can be used to copy all of the pathology report files to the server that don't exist already and ensure that the file permissions are set so that cBioPortal has read access for each report.
```
$ rsync -avzh --chmod=Fu=rwx,Fgo=r ~/Desktop/pathology_reports/ devel@westmead-cbioportal.intersect.org.au:/home/devel/pathology_reports
```

When successful, the output of this command should be similar to the following.
```
building file list ... done
./
study_es_0.TCGA-A1-A0SD.TCGA-A1-A0SD-01.pdf
study_es_0.TCGA-A1-A0SE.TCGA-A1-A0SE-01.pdf
study_es_0.TCGA-A1-A0SF.TCGA-A1-A0SF-01.pdf
study_es_0.TCGA-A1-A0SG.TCGA-A1-A0SG-01.pdf
```

When a new or updated pathology report file needs to be added, the above Rsync command can be run again and it will automatically detect those files that are new or modified and then copy them to the server.

# Adding CA125 Plots to cBioPortal

Within cBioPortal CA125 plots can be added for display within the patient view pages. As part of the automated deployment process, cBioPortal is configured to use CA125 plots that are stored internally on the server. Once a CA125 plot file has been copied to the server in the appropriate location, cBioPortal will automatically detect the added CA125 plot and display it for the corresponding study sample.

## Expected naming convention

The application expects that all CA125 plot files follow a specific naming convention. This is `studyId.patientId.CA125.pdf`. For example, given that the sample study with id `study_es_0` has been imported into cBioPortal and contains a patient with the id `TCGA-A1-A0SD`, then it would be expected that the CA125 plot file for this sample is named `study_es_0.TCGA-A1-A0SD.CA125.pdf`.

## Copying CA125 plot to the server
When displaying the patients of a study, cBioPortal looks for CA125 plots internally on the server within the `internal_ca125_plot_root` that is specified within the extra variables YML file as part of deployment and then gets automatically added to the portal configuration. To add CA125 plots to cBioPortal the PDF files need to follow the expected naming convention described above and then be copied to the path defined as the `internal_ca125_plot_root`. Once the CA125 plots get copied to this location they will be automatically detected by cBioPortal and displayed within the patient view page.

To copy a set of CA125 plots from a Linux based or OS X computer to the remote server the `rsync` command can be used similar to as documented for pathology reports, with the difference being the path specified to the local and remote directory. Assuming that there are the following CA125 plot files within a local directory `Desktop/ca125_plots/` on a local computer
```
study_es_0.TCGA-A1-A0SD.CA125.pdf
study_es_0.TCGA-A1-A0SE.CA125.pdf
study_es_0.TCGA-A1-A0SF.CA125.pdf
study_es_0.TCGA-A1-A0SG.CA125.pdf
```
and the `internal_ca125_plot_root` on the server has been defined as `/home/devel/ca125_plots`, then the following Rsync command can be used to copy all of the CA125 plot files to the server that don't exist already and ensure that the file permissions are set so that cBioPortal has read access for each report.
```
$ rsync -avzh --chmod=Fu=rwx,Fgo=r ~/Desktop/ca125_plots/ devel@westmead-cbioportal.intersect.org.au:/home/devel/ca125_plots
```

When successful, the output of this command should be similar to the following.
```
building file list ... done
./
study_es_0.TCGA-A1-A0SD.CA125.pdf
study_es_0.TCGA-A1-A0SE.CA125.pdf
study_es_0.TCGA-A1-A0SF.CA125.pdf
study_es_0.TCGA-A1-A0SG.CA125.pdf
```

When a new or updated CA125 plot file needs to be added, the above Rsync command can be run again and it will automatically detect those files that are new or modified and then copy them to the server.

# Troubleshooting

## Operation not permitted (no write access)
When using Rsync to copy pathology reports and CA125 plots to the server, a permission denied error may occur if the corresponding `internal_path_report_root` or `internal_ca125_plot_root` directory has restricted access. For example, if using `/data/pathology_reports` as the `internal_path_report_root` then it may already exist and only have write access defined for the root user. If this was the case then the following error message would be raised when attempting to Rsync. 
```
$ rsync -avzh --chmod=Fu=rwx,Fgo=r ~/Desktop/pathology_reports/ devel@westmead-cbioportal.intersect.org.au:/data/pathology_reports
building file list ... done
./
rsync: failed to set times on "/data/pathology_reports/.": Operation not permitted (1)
study_es_0.TCGA-A1-A0SD.TCGA-A1-A0SD-01.pdf
study_es_0.TCGA-A1-A0SE.TCGA-A1-A0SE-01.pdf
study_es_0.TCGA-A1-A0SF.TCGA-A1-A0SF-01.pdf
rsync: mkstemp "/data/pathology_reports/.study_es_0.TCGA-A1-A0SD.TCGA-A1-A0SD-01.pdf.uwc71i" failed: Permission denied (13)
rsync: mkstemp "/data/pathology_reports/.study_es_0.TCGA-A1-A0SE.TCGA-A1-A0SE-01.pdf.UOZLcU" failed: Permission denied (13)
rsync: mkstemp "/data/pathology_reports/.study_es_0.TCGA-A1-A0SF.TCGA-A1-A0SF-01.pdf.7Xbrsv" failed: Permission denied (13)
```

To resolve this error an extra argument `--rsync-path="sudo rsync"` can be passed to the Rsync command so that it runs on the remote server using sudo temporary root access. As such, the resulting command would be 
```
$ rsync -avzh --rsync-path="sudo rsync" --chmod=Fu=rwx,Fgo=r ~/Desktop/pathology_reports/ devel@westmead-cbioportal.intersect.org.au:/data/pathology_reports
```

## Permission Denied (ssh protection)
When running the Rsync command to transfer files to a remote server it will prompt for a password by default. However if a ssh key is required to access the server then it may respond with a permission denied error such as in the example below.
```
$ rsync -avzh ~/Desktop/pathology_reports/ devel@westmead-cbioportal.intersect.org.au:/home/devel/pathology_reports
Permission denied (publickey,gssapi-keyex,gssapi-with-mic).
rsync: connection unexpectedly closed (0 bytes received so far) [sender]
rsync error: unexplained error (code 255) at /BuildRoot/Library/Caches/com.apple.xbs/Sources/rsync/rsync-47/rsync/io.c(453) [sender=2.6.9]
```

If this occurs then an extra argument `-e 'ssh -i /path/to/ssh/key'` can be added to the Rsync command so that it connects to the server using the specified ssh key. As such, the resulting command would be
```
$ rsync -avzhe 'ssh -i /User/example/.ssh/ssh-key' --chmod=Fu=rwx,Fgo=r ~/Desktop/pathology_reports/ devel@westmead-cbioportal.intersect.org.au:/home/devel/pathology_reports
```