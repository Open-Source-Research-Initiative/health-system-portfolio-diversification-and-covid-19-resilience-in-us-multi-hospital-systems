# Data and evidence inputs

| Source | Proposed use | First check |
| --- | --- | --- |
| [AHRQ 2018 Compendium and Hospital Linkage File](https://www.ahrq.gov/chsp/data-resources/compendium-2018.html) | Baseline system membership and hospital identifiers | Verify the hospital eligibility flags, system assignments, and CCN representation. |
| [CMS HCRIS hospital cost reports](https://www.cms.gov/data-research/statistics-trends-and-reports/cost-reports) | Hospital fiscal-year finance, utilization, and baseline portfolio proxies | Resolve duplicate or revised reports and document worksheet fields and fiscal-period alignment. |
| [HHS facility-level COVID-19 hospital capacity data](https://healthdata.gov/Hospital/COVID-19-Reported-Patient-Impact-and-Hospital-Capa/anag-cw7u) | Facility-week capacity, occupancy, and surge measures | Document CCN coverage, suppression, reporting changes, and valid denominators. |

Provider documentation is indexed in [the source register](../sources.csv). Release files, access and reuse terms, and actual linkage coverage remain to be checked during feasibility work. The public-data pilot uses facility- and system-level records.

Record the source, release or version, retrieval date, variables, units, missing-value codes, and reuse terms. Retain the code or steps that transform the inputs.

Use the [open-format guide](https://github.com/Open-Source-Research-Initiative/osri/blob/8c39a0a36c0e962060659b1d51f666c367f9464a/governance/open-formats.md). A comma-separated values (CSV) table needs a dictionary that defines its columns. Some scientific data need a domain format.

Keep small shareable inputs here when permitted. Use approved external storage for large or restricted material and keep a shareable manifest. Do not commit credentials or restricted files.

For missing access, use the [resource request guide](https://github.com/Open-Source-Research-Initiative/osri/blob/main/governance/resource-requests.md).
