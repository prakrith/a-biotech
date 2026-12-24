# Basespace

Personal account, accessed via web app and CLI (`bs`) 1.7.1.

## Runs

- 250990772. 221019_VH01067_23_AACCJ7YM5 (NextSeq 2000: NEBNext Immune Sequencing Kit, P1 600 cycles). Illumina demo, owned by CoreApps Production. Read-only.

## Projects

- 378853479. NextSeq 2000: NEBNext Immune. Original FASTQs for run 250990772, plus samplesheet `NEB_NS2K_P1_600c_1_r_reverse.csv`.
- 533820287. test. Owned by me for writes.

### BCL Convert CLI
```sh
# 1. Upload the sample sheet (to a project you own)
bs upload dataset -p 533820287 -t common.files SampleSheet.csv
bs list datasets --project-id 533820287
bs dataset delete --id ds.549ad82e11fa432e8d80396ba0d43e4e

# 2. Launch BCL Convert (app 19190171, v4.6.3000)
bs launch application -i 19190171 \
  -o app-session-name:"NGSR001" \
  -o run_folder:250990772 \
  -o sample_sheet:45445787158 \
  -o ICAPipelineParameter__tiles:1101

# 3. Check
bs appsession get --id 988655677
bs list projects
```

## Re-demultiplexing with BCL Convert

- Output goes to the project named in the sample sheet's `[Cloud_Data]` `ProjectName`. If that project doesn't exist, it is created. Launching from inside a project does not decide where output goes.
- The override sample sheet must already be in BaseSpace. The web app's picker can't upload from your computer, so upload it first.
- If no override is given, the run's `SampleSheet.csv` is used. If that file is missing, the analysis aborts.
