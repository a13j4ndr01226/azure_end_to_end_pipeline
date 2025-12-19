# Azure Data Factory and Azure Platform Concepts

This document explains key Azure Data Factory and Azure platform concepts, including security, pipeline orchestration, expressions, dataset design, and file formats.

---

## 1. Why should one use Azure Key Vault when working in the Azure environment? What are the alternatives? What are the pros and cons?

Azure Key Vault is used in the Azure environment to securely store and manage sensitive information such as passwords, connection strings, API keys, and certificates. It allows Azure services like Azure Data Factory to retrieve secrets at runtime without exposing them in source code or configuration files. This improves security, enables centralized secret management, and supports access control and auditing through Azure Active Directory.

Alternatives to Azure Key Vault include storing credentials in environment variables, configuration files, or directly in Azure Data Factory linked services. Other alternatives include Azure App Configuration for non-sensitive values, HashiCorp Vault for cloud-agnostic secret management, or secret managers provided by other cloud platforms such as AWS or Google Cloud. These options are often used in smaller projects or non-Azure environments.

The main benefits of Azure Key Vault are strong security, centralized secret management, Azure AD integration, support for secret rotation, and native integration with Azure services. The drawbacks include additional cost, increased setup and operational complexity, slight latency when retrieving secrets over the network, and dependency on an Azure-specific service, which can increase vendor lock-in.

---

## 2. How do you achieve loop functionality within an Azure Data Factory pipeline? Why would you need to use this functionality?

Loop functionality in Azure Data Factory is implemented using control flow activities rather than traditional programming loops. The ForEach activity is used to iterate over a collection of items such as files, table names, or date values. The Until activity repeatedly executes activities until a specified condition is met.

This functionality is needed in data pipelines to process multiple files or partitions dynamically, handle batch ingestion across multiple sources, retry operations, and build scalable pipelines without duplicating logic. Looping enables pipelines to adapt to changing data volumes and structures.

---

## 3. What are expressions in Azure Data Factory? How are they helpful when designing a data pipeline?

Expressions in Azure Data Factory are dynamic statements that are evaluated at runtime. They are used to build values such as file paths, table names, parameter values, and conditional logic based on pipeline inputs or system variables. Expressions make pipelines flexible and reusable by allowing them to respond to changing data.

For example, an expression can be used to generate a folder path based on the current date so that a pipeline automatically processes daily data without manual updates. By using expressions, pipelines can be metadata-driven and avoid hardcoded values.

---

## 4. What are the pros and cons of parameterizing a dataset in an Azure Data Factory pipeline activity?

Parameterizing a dataset allows the same dataset definition to be reused for different files, folders, or tables by passing values at runtime. This reduces duplication, improves maintainability, and supports dynamic ingestion patterns in scalable data pipelines.

However, parameterized datasets can be harder to debug and understand, especially when many parameters and expressions are used. Over-parameterization can reduce readability and increase the risk of configuration errors.

---

## 5. What are the supported file formats and compression codecs in Azure Data Factory? When would you use Parquet, ORC, or AVRO?

Azure Data Factory supports common file formats such as CSV, JSON, AVRO, PARQUET, ORC, XML, and binary formats. It also supports compression codecs including Gzip, Snappy, Bzip2, Deflate, and Zlib. This allows pipelines to work with structured and semi-structured data across different storage systems.

Parquet is typically used over ORC in Azure-based data platforms because it is widely supported by services such as Azure Synapse, Databricks, and Spark. It is optimized for analytical workloads and column-based querying. ORC is more commonly used in Hive and legacy Hadoop environments.

AVRO is chosen over Parquet during ingestion or streaming use cases because it is row-based, supports schema evolution, and handles frequently changing data structures well. Parquet is preferred for analytics and reporting due to its efficient storage and query performance. A common pattern is to ingest data in AVRO format and later transform it into Parquet for analytical workloads.

---

## Additionally, this repo has screenshots of each step as performed in this end-to-end ETL. (Step 1 - 23)