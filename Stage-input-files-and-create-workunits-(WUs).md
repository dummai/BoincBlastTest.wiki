# Stage input files and create workunits (WUs)

0. Input files must be prepared to be packaged into WUs.
   * In this example, we used a file of [whole genome sequencing data](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/NA12878/NIST_NA12878_HG001_HiSeq_300x/131219_D00360_005_BH814YADXX/Project_RM8398/Sample_U0a/U0a_CGATGT_L001_R1_001.fastq.gz)
   * The file was split into smaller chunks using this [Python script](https://github.com/biopython/biopython.github.io/blob/master/wiki/Split_large_file.md).

1. Create WU template ([example](https://github.com/dummai/BoincBlastTest/blob/master/xml/blastn_wu)) for letting BOINC server know how to package input files and applications into a WU.  More information about WU template is [here](https://boinc.berkeley.edu/trac/wiki/JobTemplates).

2. Create result template ([example](https://github.com/dummai/BoincBlastTest/blob/master/xml/blastn_re)) for letting BOINC client know how to return output files. More information about WU template is [here](https://boinc.berkeley.edu/trac/wiki/JobTemplates).

3. Stage file using this command line:
   ```
$ ./bin/stage_file --copy --gzip file_to_send
   ```
   * `--copy` = Do not delete the original file from the server.
   * `--gzip` = Compress the file (gzip format) before sending out. This might reduce data transfer time.
   * All files listed in WU template (i.e. files that must be packaged in WU) must be staged.
   * If a lot of files need to be staged, a bash file generated manually or by script ([example Python script](https://github.com/dummai/BoincBlastTest/blob/master/PyScripts/stage_file.py)) could be run to stage input files in batch. (Note that `chmod` command will be need to allow bash file execution.)

4. Create WU using this command line:
   ```
$ ./bin/create_work --appname blast --wu_name WU_01 \
--wu_template templates/blastn_wu --result_template templates/blastn_re \
–-target_nresults 1 -–min_quorum 1 query.fa hg38.nhr hg38.nin hg38.nsq blastn.exe
   ```
   * `--app_name` for calling an application to be used with the WU.
   * `--wu_name`  to assign a unique ID for the WU used by BOINC for tracking the WU. 
   * `--wu_template` and `--result_template` for calling appropriate workunit template and result template, respectively     
   * __Optional__ `--target_nresults 1` and `--min_quorum 1` are for turning validation by homogenous redundancy off, especially in grid computing setup, since all client machines can be trusted.
   * Names of input files including a query, a database and an application indicated in the ‘we_template’ were added to the end of the command line. 
   * If a lot of WUs need to be created, a bash file generated manually or by script ([example Python script](https://github.com/dummai/BoincBlastTest/blob/master/PyScripts/creat_work.py)) could be run to create WUs in batch. (Note that `chmod` command will be need to allow bash file execution.)
 