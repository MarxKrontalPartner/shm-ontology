# Monitoring Data API & Ontology

This repository contains the public specification of the Monitoring Data API together with the accompanying ontology used for the semantic integration of structural health monitoring data into Digital Twins and property tables for monitoring projects as well as sensors.

![visualisation of the ontology](ontology_visualisation.png)

The repository is intended as a reference implementation accompanying the publication:

> **Monitoring Data in the Digital Twin – Requirements, Models and Interfaces**
>
> Andreas Jansen, Jascha Vent, Matthias Petersen-Tulipan

## Contents

```txt
.
├── BIM_Merkmalstabellen_Stand_202607.pdf
│
├── mkp_data_api.yml
│
├── ontology_visualisation.png
│
├── ontology.ttl
│
└── README.md
```

### Monitoring Data API

The OpenAPI specification defines a lightweight HTTP interface for accessing structural monitoring data.

The API separates

- project management
- semantic measurement topics
- physical measurement channels
- time-series data queries

from the underlying storage technology.

The specification intentionally remains independent of any database implementation or monitoring software.

### Monitoring Ontology

The ontology provides a semantic model describing

- monitoring projects
- assets
- bridge structures
- measurement systems
- sensors
- channels
- measurements
- IFC models

The ontology is intended to support semantic interoperability between Digital Twins, BIM models and monitoring platforms.

## Design Principles

The proposed architecture follows a federated approach.

Static information describing the monitoring system is exchanged using semantic models (e.g. IFC or ontology-based metadata), while continuously generated monitoring data is provided through a dedicated web API.

This separation allows monitoring providers to retain ownership of their data while enabling interoperable integration into Digital Twins.

## License

To be defined.

## Citation

If you use this work, please cite:

Jansen, A.; Vent, J.; Petersen-Tulipan, M. (2026) _Monitoring Data in the Digital Twin – Requirements, Models and Interfaces._ Bautechnik 103 (in review).
