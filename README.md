# QcrB Inhibition (M. tuberculosis)

Grades compounds for inhibition of QcrB, a subunit of the mycobacterial cytochrome bcc-aa3 oxidoreductase and the target of Q203 and other clinical-stage antitubercular agents. Khan and colleagues took 350 molecules with intracellular Mycobacterium tuberculosis potency values from a patent, 214 of them active, 58 moderately active and 78 inactive, and found a support vector machine over ECFP6 fingerprints separated the three classes best. Known imidazopyridine amide inhibitors were recovered as actives.

This model was incorporated on 2023-04-06.
Last packaged on 2025-10-16.

## Information
### Identifiers
- **Ersilia Identifier:** `eos24jm`
- **Slug:** `qcrb-tb`

### Domain
- **Task:** `Annotation`
- **Subtask:** `Activity prediction`
- **Biomedical Area:** `Tuberculosis`
- **Target Organism:** `Mycobacterium tuberculosis`
- **Tags:** `Antimicrobial activity`

### Input
- **Input:** `Compound`
- **Input Dimension:** `1`

### Output
- **Output Dimension:** `1`
- **Output Consistency:** `Fixed`
- **Interpretation:** Predicted QcrB activity class, where 1 is active below 1 uM and 3 is inactive above 20 uM.

Below are the **Output Columns** of the model:
| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| class | integer | low | Activity class from 1 to 3 where a lower class is more active: 1 active (QIM < 1 uM) - 2 moderately active (1 to 20 uM) - 3 inactive (QIM > 20 uM) |


### Source and Deployment
- **Source:** `Local`
- **Source Type:** `External`
- **DockerHub**: [https://hub.docker.com/r/ersiliaos/eos24jm](https://hub.docker.com/r/ersiliaos/eos24jm)
- **Docker Architecture:** `AMD64`, `ARM64`
- **S3 Storage**: [https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos24jm.zip](https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos24jm.zip)
- **Apptainer**: [https://models-sif.s3.eu-north-1.amazonaws.com/eos24jm_v1.sif](https://models-sif.s3.eu-north-1.amazonaws.com/eos24jm_v1.sif)

### Resource Consumption
- **Model Size (Mb):** `3`
- **Environment Size (Mb):** `787`
- **Image Size (Mb):** `779.55`

**Computational Performance (seconds):**
- 10 inputs: `27.68`
- 100 inputs: `17.6`
- 10000 inputs: `55.02`

### References
- **Source Code**: [https://github.com/CoutinhoLab/Q-TB/](https://github.com/CoutinhoLab/Q-TB/)
- **Publication**: [https://doi.org/10.1021/acsomega.2c01613](https://doi.org/10.1021/acsomega.2c01613)
- **Publication Type:** `Peer reviewed`
- **Publication Year:** `2022`
- **Ersilia Contributor:** [GemmaTuron](https://github.com/GemmaTuron)

### License
This package is licensed under a [GPL-3.0](https://github.com/ersilia-os/ersilia/blob/master/LICENSE) license. The model contained within this package is licensed under a [CC0-1.0](LICENSE) license.

**Notice**: Ersilia grants access to models _as is_, directly from the original authors, please refer to the original code repository and/or publication if you use the model in your research.


## Use
To use this model locally, you need to have the [Ersilia CLI](https://github.com/ersilia-os/ersilia) installed.
The model can be **fetched** using the following command:
```bash
# fetch model from the Ersilia Model Hub
ersilia fetch eos24jm
```
Then, you can **serve**, **run** and **close** the model as follows:
```bash
# serve the model
ersilia serve eos24jm
# generate an example file
ersilia example -n 3 -f my_input.csv
# run the model
ersilia run -i my_input.csv -o my_output.csv
# close the model
ersilia close
```

## About Ersilia
The [Ersilia Open Source Initiative](https://ersilia.io) is a tech non-profit organization fueling sustainable research in the Global South.
Please [cite](https://github.com/ersilia-os/ersilia/blob/master/CITATION.cff) the Ersilia Model Hub if you've found this model to be useful. Always [let us know](https://github.com/ersilia-os/ersilia/issues) if you experience any issues while trying to run it.
If you want to contribute to our mission, consider [donating](https://www.ersilia.io/donate) to Ersilia!
