## Prerequisites

You will need
- wget
- libreoffice

## Database Update Script

Updating the databases manually as a developer can be done using the following script:

```bash
wget -O db/npa_report.csv https://www.nationalnanpa.com/nanp1/npa_report.csv
wget -O db/5XX_report.txt https://nationalnanpa.com/nanp1/All5XXNXXCodesReport.txt
wget -O db/special_handling.xlsx https://nationalnanpa.com/reports/Codes_requiring_special_handling.xlsx
libreoffice --headless --convert-to csv db/special_handling.xlsx --outdir db
rm db/special_handling.xlsx
```

