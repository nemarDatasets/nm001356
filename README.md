# CIRE: A Chinese EEG Dataset for decoding speech intention modulated by prosodic emotion

## What this dataset is

**Scope of this NEMAR copy (raw EEG only):** the title above is the published title of the Science Data Bank release (https://doi.org/10.57760/sciencedb.23372, version V4, CC0-1.0). This NEMAR copy contains only the raw, unsegmented continuous EEG recordings from `rawData.zip` (38 participants, 188 EDF recordings across up to five blocks per participant, 51.26 h). It does not include the original spoken audio stimuli or the processed data and feature files (preprocessed 256 Hz EEGLAB EEG, Wav2Vec2 acoustic embeddings and word-level alignment tables), which remain available in the source release.

Raw continuous scalp EEG (Neuroscan Quik-Cap and SynAmps 2/RT, 1000 Hz, EDF) from 38 Mandarin-speaking university students who listened to spoken Chinese sentences whose prosody conveyed a literal or a non-literal (ironic) attitudinal intention and judged the speaker's intended meaning by key press (`task-CIRE`). This dataset holds the raw, unsegmented recordings only; the source record's preprocessed EEG, audio stimuli, acoustic embeddings and word-level labels are not included. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

## Source

- Source title: CIRE: A Chinese EEG Dataset for decoding speech intention modulated by prosodic emotion
- Source record: Zhang, Gaoyan; He, Shengrui; Li, Zhongjie; Dang, Jianwu; Luo, Yingyi (2025). Science Data Bank, version V4, https://doi.org/10.57760/sciencedb.23372 , https://www.scidb.cn/en/detail?dataSetId=4fefa14727964e72a4ae47470b8eb144&version=V4
- Licence of the source record: CC0 1.0 (public domain dedication). This dataset is distributed under the same licence (`CC0-1.0`).
- Publication: He, S., Li, Z., Dang, J., Luo, Y., & Zhang, G. (2025). CIRE: A Chinese EEG Dataset for decoding speech intention modulated by prosodic emotion. Scientific Data, 12, 1664. https://doi.org/10.1038/s41597-025-05957-y . Its Data Records section and reference list cite the source record (doi:10.57760/sciencedb.23372).

## What was converted and what was left out

- Converted: the raw, unsegmented 1000 Hz EDF recordings of the record's raw data archive (`rawData.zip`), which the publication describes as unprocessed data at the original sampling rate, together with the participant table. The source already used BIDS-style subject and session names, which are kept.
- Left out: the preprocessed EEG (EEGLAB, 256 Hz), the audio stimuli, the Wav2Vec2 acoustic embeddings and the word-level alignment tables. They remain available in the source record.
- The EDF signal samples were not modified. The EDF header's patient, recording and start-date fields were anonymised and the physical-dimension text of the channels was normalised to `uV`.

## Participants, sessions and recordings

- Participants: 38. The publication states that 40 students were recruited and two were excluded (one for poor EEG signal quality, one for behavioural performance more than three standard deviations below the mean), leaving data from 38 participants; the record holds these 38 (`sub-01` to `sub-38`). `participants.tsv` lists the labels only; per-participant demographics were not included because they could not be checked against the record's participant table. The publication reports for the group: 20 females and 18 males, mean age 21.92 years (SD 1.79), 36 right-handed and 2 left-handed.
- Sessions: `ses-01` to `ses-05` are the experiment's five blocks as labelled in the source. Two blocks are absent (`sub-05` `ses-02`, `sub-32` `ses-05`); the publication states that use of the emergency stop button led to the exclusion of two blocks.
- Recordings: 188 continuous recordings (38 participants x 5 blocks, minus 2), 51.26 h in total, measured from the EDF file headers (12 to 26 minutes each).
- Task label `CIRE`: the source's label for the spoken-utterance intention-judgement task.
- Events: `events.tsv` lists the EDF annotations of each recording. `trial_type` holds the annotation code as stored in the file (for example 10, 11-14, 21-24, 101, 102, 255). The `value` column is an index assigned when the annotations were read and is not consistent between files; use `trial_type`. The record and the publication do not document the meaning of each code.

## Channels

Each recording stores 122 EEG channels (extended 10-5 positions) at 1000 Hz plus the EDF annotation track (listed as `EDF Annotations`, type `MISC`). The publication describes the recording as made with a 128-channel cap, with AFz as ground and FCz as reference; the source EDF files hold 122 EEG channels.

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (Methods, Subjects): "Participants signed written informed consent prior to the experiment, which included their agreement to the use and public release of anonymized data that contain no directly identifiable personal information, and received monetary compensation for their participation. This study was approved by the Ethics Committee of Tianjin University (TJUE-2022-133)."

## Citation

Please cite the source record (Zhang, He, Li, Dang & Luo, 2025, "CIRE: A Chinese EEG Dataset for decoding speech intention modulated by prosodic emotion", Science Data Bank, https://doi.org/10.57760/sciencedb.23372 , version V4) and the publication (https://doi.org/10.1038/s41597-025-05957-y).
