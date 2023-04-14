# DICOM Instance Test Info
- This page about test info of raccoon-dicom

## DICOM Instances' Info
| Patient ID   | Procedure Code | Modality | Series Count | Image Count   |
|--------------|----------------|----------|--------------|---------------|
| C3L-00277    | 36643-5        | DX       | 1            | 1             |
| C3N-00953    | 42274-1        | CT       | 3            | 11            |
| TCGA-G4-6304 | 42274-1        | CT       | 3            | 14            |
| 123456       |                | SM       | 1            | 1 (Frame: 15) |

## Test Search For Studies
### Query By `StudyDate (0008, 0020)`
- StudyDate=19990101-19991231
  - Expect 2 matches
- StudyDate=20220101-20221231
  - Expect 0 match

### Query By `PatientName (0010, 0010)` & `StudyDate (0008, 0020)`
- PatientName=TCGA\*&StudyDate=20100101-20101231
  - Expect 0 match
- PatientName=TCGA\*&StudyDate=19990101-19991231
  - Expect 1 match

### Query By `PatientName (0010, 0010)` & `PatientBirthDate (0010, 0030)`
- PatientName=ChestXR\*&PatientBirthDate=19590101
  - Expect 0 match
- PatientName=ChestXR\*&PatientBirthDate=19601218
  - Expect 1 match