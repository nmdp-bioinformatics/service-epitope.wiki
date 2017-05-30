# Alleles
Returns alleles with their associated immunogenicity groups.\
***
HTTP Method: **GET**\
/alleles\
**Request:** Request query parameters
* allele: allele name or URI
* group: group number (0-3)
* race: race code

**Response:** Response HTTP OK 200\
Response body = application/json\
_Example_
``` 
[
  {
    "allele": "HLA-DPB1*01:01",
    "group": 3,
    "race": "NAMER",
    "frequency": 0.05153
  },...
]
```
/alleles/{allele}\
**Request:** Request query parameters
* allele: allele name or URI
* race: race code

**Response:** Response HTTP OK 200\
Response body = application/json\
_Example_
``` 
{
  "allele": "HLA-DPB1*01:01",
  "group": 3,
  "race": "NAMER",
  "frequency": 0.05153
}
```
***
HTTP Method: **POST**\
/alleles\
***
# Groups
Returns immunogenicity groups with their associated alleles.
***
HTTP Method: **GET**\
/groups\
**Request:** Request query parameters
* alleles
* groups
* race

**Response:** Response HTTP OK 200\
Response body = application/json\
_Example_
``` 
[
  {
    "group": 0,
    "race": "NAMER",
    "probability": 0.00056,
    "alleleList": [
      "HLA-DPB1*120:01N",
      "HLA-DPB1*154:01N",
      "HLA-DPB1*159:01N",
      "HLA-DPB1*161:01N",
      "HLA-DPB1*216:01N",
      "HLA-DPB1*218:01N",
      "HLA-DPB1*328:01N",
      "HLA-DPB1*357:01N",
      "HLA-DPB1*382:01N",
      "HLA-DPB1*401:01N",
      "HLA-DPB1*403:01N",
      "HLA-DPB1*450:01N",
      "HLA-DPB1*455:01N",
      "HLA-DPB1*507:01N",
      "HLA-DPB1*551:01N",
      "HLA-DPB1*570:01N",
      "HLA-DPB1*598:01N",
      "HLA-DPB1*61:01N",
      "HLA-DPB1*64:01N"
    ]
  },
  {
    "group": 3,
    "race": "NAMER",
    "probability": 0.99944,
    "alleleList": [
      "HLA-DPB1*01:01"
    ]
  }
]
```
/groups/{group}\
**Request:** Request query parameters
* group (0-3)

**Response:** Response HTTP OK 200\
Response body = application/json\
_Example_
``` 
{
  "group": 3,
  "alleleList": [
    "HLA-DPB1*01:01",
    "HLA-DPB1*01:01:01:01",
    ...,
  ]
}
```
***
HTTP Method: **POST**\
/groups\
***
# Matches

***

**PATCH** and **DELETE** not supported.

