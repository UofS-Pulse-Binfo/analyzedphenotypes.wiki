We decided to do more formal benchmarking on two of our modules for the ISMB 2017 Conference. The details of such are included here for the benefit of the community :-). 

## Caveats
1. All timings were done on the same hardware (see specification below).
2. Queries were timed at the database level using PostgreSQL 9.4.10 EXPLAIN ANALYZE [query] and as such don't include rendering time in Tripal. Note: the addition of the analyze keyword ensures the query is actually run and the actual total time was reported.
3. The system the tests were run on includes a production Tripal site with small and uneven load. The tests were run 3 times on the same day over the span of at least 4 hours to help mitigate the differences in load.
4. Datasets are computationally derived with no missing data points.

## Timings
Timings were done on [DATE] **Yet to be done**

| Dataset | Query | Rep1 | Rep2 | Rep3 | Average |
|---|---|---|---|---|---|
| #1 |  |   |   |   |   |
| #1 |  |   |   |   |   |
| #1 |  |   |   |   |   |
| #2 |  |   |   |   |   |
| #2 |  |   |   |   |   |
| #2 |  |   |   |   |   |

- See "Datasets" for a description of the datasets the tests were run on and how they were generated.
- See "Queries" section below for the exact queries executed.
- See "Hardware" section for the specification of the database server all tests were run on.

## Datasets
The queries were tested on two phenotypic datasets with different composition. Both datasets were generated using the [Generate Tripal Data Drush module](https://github.com/UofS-Pulse-Binfo/generate_trpdata); specifically, the drush generate-phenotypes command. While the data is computationally derived, it does attempt to simulate real data by choosing the range of values for each trait and then generating quantitative values along a normal distribution. Furthermore, it is ensures that replicate values are within 3 units of each other.

| Name | Trait | SiteYears | Germplasm | Measurements (Averaged across reps) |
| --- | --- | --- | --- | --- |
| Dataset #1 | 100 | 100 | 4500 | 135 million |
| Dataset #2 | 100 | 10,000 | 45| 135 million |

## Queries
The queries executed represent those used to summarize phenotypic data results. Keep in mind that the results from the queries may be further processed before display and that times reported here do not include render times as stated in the caveats section above.

### Quantitative Measurement Distribution
This is the query executed to extract the quantitative data collected for a single trait within a single experiment. The data retrieved represents pre-computed means per germplasm and site-year combination.

**Details to come**

### Qualitative Breakdown
This is the query executed to extract the qualitative data collected for a single trait within a single experiment. The data retrieved represents the observed value per germplasm and site-year combination.

**Details to come**

### Experiment Summary
This is the query executed on the main phenotype page which summarizes how many traits, experiments, unique site-years and measurements (averaged across reps) in the current Tripal site broken down by crop/organism.

**Details to come**

## System Specification
Our Production Tripal site is setup on a dedicated two-box system (webserver + database server) with Apache + PHP installed on the first box and PostgreSQL installed on the second box. All testing for this benchmarking was done on a clean Tripal v3 site setup on the same two boxes in order to show queries time on a Production Server versus a less powerful Development server.

- RAID 10 configuration
- Debian GNU/Linux 8.7 (jessie)
- PostgreSQL 9.4.10
- Minimal PostgreSQL configuration tuning
- Hardware Specification (Database Server only)
  - Lenovo X3650 M5 2U Rackmount
  - Server 2x Xeon 6C E52643 V3 3.4GHz
  - 128GB RAM (8x 16GB TruDDR4 Memory (2Rx4, 1.2V) LP RDIMM) 1x ServeRAID M5210 Controller w/ 1GB Flash/RAID 5 Upgrade
  - 8x 600GB 15K 6Gbps SAS 2.5in G3HS HDD
  - Redundant Power Supplies
  - 4x 1GbE Onboard Ethernet