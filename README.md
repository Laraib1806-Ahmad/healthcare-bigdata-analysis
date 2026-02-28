# Scalable Healthcare Data Processing

**Pandas vs Spark vs Dask – Performance & Scalability Analysis**

---

## Overview

This project benchmarks structured healthcare data processing using three frameworks:

- **Pandas** (single-node, in-memory)  
- **Apache Spark (PySpark)** (distributed computing)  
- **Dask** (parallel computing on local cluster)  

The goal was not just to “use big data tools,” but to measure scalability behavior, partition efficiency, caching impact, and distributed overhead under realistic workloads.

---

## Dataset

**Synthetic Healthcare Admissions Dataset (CSV)**  

Includes:

- Patient demographics  
- Admission & discharge details  
- Diagnosis records  
- Hospital attributes  

Used to simulate structured healthcare analytics workloads.

---

## Core Engineering Tasks

- Data cleaning and preprocessing  
- Outlier detection using IQR  
- Aggregations and group-by benchmarking  
- Filtering performance comparison  
- Distributed transformations  
- Spark RDD vs DataFrame API comparison  
- Spark SQL query execution  
- Partition skew analysis  
- Cache vs non-cache runtime comparison  

---

## Key Findings

- Pandas outperforms Spark/Dask for small datasets due to zero distributed overhead  
- Spark introduces startup and shuffle overhead, making it inefficient at small scale  
- Spark scales better with increasing data size, especially for aggregation-heavy workloads  
- Partition imbalance significantly degrades Spark performance  
- Caching reduces repeated Spark computation time substantially  
- Dask offers parallelism with lower setup cost but less optimization compared to Spark  

> Distributed systems trade simplicity for scalability.

---

## Performance Insights

The project includes runtime comparison analysis and partition distribution visualization.  

Benchmarked operations:

- Aggregation  
- GroupBy  
- Filtering  
- Transformation chains  

Focus was placed on:

- Execution time  
- Partition distribution  
- Shuffle impact  
- Caching behavior  

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Apache Spark (PySpark)  
- Dask  

---

## How to Run

```bash
git clone https://github.com/your-username/healthcare-bigdata-analysis.git
cd healthcare-bigdata-analysis
pip install -r requirements.txt
cd notebooks
jupyter notebook healthcare_bigdata_analysis.ipynb


## Future Work

* Benchmark at multi-GB scale
* Deploy on real Spark cluster (not local mode)
* Add distributed ML pipeline
* Implement structured logging for performance metrics
* Convert notebook into production-grade modular pipeline

---

## Why This Project Matters

This project demonstrates practical understanding of:

* Distributed computation trade-offs
* Data partitioning and skew
* Caching strategy optimization
* When **not** to use Spark
* Framework selection based on workload characteristics

It moves beyond “I used Spark” and into “I understand when Spark makes sense.”

