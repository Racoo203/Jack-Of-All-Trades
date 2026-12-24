---
title: "Object Storage"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Azure Blob Storage"
unit: "Cloud Data Services"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Blob Storage); Microsoft Learn, Access tiers for blob data"
tags: [cloud-computing, azure, storage]
---
## Definition
**Object storage** keeps files as **objects**: a sequence of bytes, a name and some metadata, read and written through HTTP. It suits large amounts of data that are written once and read many times: raw files, images, models, backups. In Azure it is **Blob Storage** (*binary large object*); in AWS it is S3.

```
storage account          unique name in all Azure
└── container            sales
    └── blob             raw/2026/11/orders.csv
```

## Properties
### It is not a file system
The folder `raw/2026/11/` does not exist: it is part of the name, and listing "a folder" is listing the names that start with a prefix. Two consequences:
- renaming a folder means copying and deleting every object in it;
- a good prefix, such as the date, lets a program read only what it needs.

A **data lake** (Azure Data Lake Storage Gen2) is Blob Storage with the *hierarchical namespace* turned on, which adds real folders. Then renaming one is a single operation.

### Compared with a database
| | Object storage | [[Azure SQL Database]] |
|---|---|---|
| Unit | whole object | row |
| Change one value | rewrite the object | `UPDATE` |
| Search | by name | by any column |
| Cost per GB | low | high |
| Good for | raw data, images, models | data that are queried and changed |

A common combination is to keep the files in object storage and their names in the database.

### Access tiers
| Tier | Minimum stay | First byte |
|---|---|---|
| Hot | none | milliseconds |
| Cool | 30 days | milliseconds |
| Cold | 90 days | milliseconds |
| Archive | 180 days | hours, up to 15 |

Going down, storing costs less and reading costs more. Deleting before the minimum stay is charged as if it had been completed.

### When a cooler tier pays
<!-- ADDED: canonical, not in source notes -->
Let the tiers cost $s_h>s_c$ to store one GB for a month and $r_h<r_c$ to read one GB, and let a fraction $f$ of the data be read each month. The cool tier is cheaper when $s_c+f r_c<s_h+f r_h$, that is
$$
f<\frac{s_h-s_c}{r_c-r_h}.
$$

### Two people writing at once
Each version of an object has a label, the **ETag**. A program can say "write only if the ETag is still the one I read". If somebody changed it in between, the service answers 412 and nothing is lost. This avoids the lost update described in [[Database Transaction]].

## Examples
Run on Azurite, the local emulator:

```python
import io, os
import pandas as pd
from azure.storage.blob import BlobServiceClient

service = BlobServiceClient.from_connection_string(os.environ["SALES_STORAGE"])
box = service.get_container_client("sales")

blob = box.get_blob_client("raw/2026/11/orders.csv")
blob.upload_blob(b"id,amount\n1,20\n2,35\n", overwrite=True)

names = [b.name for b in box.list_blobs(name_starts_with="raw/2026/")]
df = pd.read_csv(io.BytesIO(blob.download_blob().readall()))
df["amount"].sum()      # 55
```

Without `overwrite=True`, uploading to a name that exists raises `ResourceExistsError`.

**Tier.** With invented prices $s_h=0.020$, $s_c=0.010$, $r_h=0$ and $r_c=0.010$, the limit is $f<1$: the cool tier wins if less than the whole set is read each month.

## See also
[[Azure SQL Database]], [[Azure Data Factory]], [[Azure Databricks]], [[Data Ingestion for Machine Learning]], [[Cloud Cost Management]], [[Serverless Computing]]
