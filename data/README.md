# Data

The CMS data files are **not stored in this repository**. They are public and free to download from CMS.

**Source:** [CMS 2008–2010 Data Entrepreneurs' Synthetic Public Use File (DE-SynPUF)](https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-claims-synthetic-public-use-files/cms-2008-2010-data-entrepreneurs-synthetic-public-use-file-de-synpuf)

**Download page for Sample 1:** [DE-SynPUF Sample 1](https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/DESample01)

## Files used

From Sample 1, download and extract these ZIP files into `data/raw/`:

| File | Extracted CSV |
|---|---|
| DE1.0 Sample 1 2008 Beneficiary Summary File | `DE1_0_2008_Beneficiary_Summary_File_Sample_1.csv` |
| DE1.0 Sample 1 2009 Beneficiary Summary File | `DE1_0_2009_Beneficiary_Summary_File_Sample_1.csv` |
| DE1.0 Sample 1 2010 Beneficiary Summary File | `DE1_0_2010_Beneficiary_Summary_File_Sample_1.csv` |
| DE1.0 Sample 1 2008–2010 Inpatient Claims | `DE1_0_2008_to_2010_Inpatient_Claims_Sample_1.csv` |

The notebook expects these paths:

```
data/raw/176541_DE1_0_2008_Beneficiary_Summary_File_Sample_1/DE1_0_2008_Beneficiary_Summary_File_Sample_1.csv
data/raw/176549_DE1_0_2008_to_2010_Inpatient_Claims_Sample_1/DE1_0_2008_to_2010_Inpatient_Claims_Sample_1.csv
```

If your extracted folder names differ, update the paths in the notebook's Setup cell.

**Documentation:** the DE-SynPUF Data Users Document and Codebook are linked on the same CMS download page.
