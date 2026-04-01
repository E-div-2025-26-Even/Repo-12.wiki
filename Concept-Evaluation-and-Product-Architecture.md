# PUGH CHART

|Design Objectives| Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|-----------------|---------|----------|----------|----------|----------|----------|
|Safety|9|+|0|-|0|-|
|Ease of use|7|+|0|-|0|-|
|Portability|5|+|0|-|0|-|
|Use of standard|6|+|+|0|0|-|
|Cost|6|+|0|+|0|+|
|Score(+)||33|6|6||6|
|Score (-)||0|0|-21||-27|
|Total||33|6|-15|0|21|




# 5.1 JUSTIFICATIONS FOR SCORE GIVEN
| Design No. | Objective      | Score | Justification                                                                 |
|------------|----------------|-------|-------------------------------------------------------------------------------|
| 1          | Safety         | 9     | Flame sensor with water pump gives faster fire detection and controlled extinguishing compared to datum design |
|            | Ease of use    | 7     | ESP32 based control with simple operation and automatic detection makes it easier to operate |
|            | Portability    | 5     | Compact tracked system and lightweight Li-ion battery improve mobility compared to datum |
|            | Use of standard| 6     | Uses commonly available sensors and components like ESP32, IR sensor and servo motor |
|            | Cost           | 6     | Components are economical and easily available making the overall system cheaper |
| 2          | Safety         | 0     | Temperature sensor detects heat but not as quickly as flame detection; similar to datum |
|            | Ease of use    | 0     | Arduino based system requires similar setup and control complexity as datum |
|            | Portability    | 0     | Two-wheel drive provides similar mobility compared to the datum design |
|            | Use of standard| 1     | Arduino and basic sensors are widely used and easy to integrate |
|            | Cost           | 0     | Overall cost is similar to the datum design |
| 3          | Safety         | -9    | Smoke sensor detection may delay response compared to direct flame sensing |
|            | Ease of use    | -7    | Raspberry Pi system requires more complex programming and setup |
|            | Portability    | -5    | Omni wheel system is slightly complex and heavier |
|            | Use of standard| 0     | Components are standard but integration is moderately complex |
|            | Cost           | -6    | Raspberry Pi and additional components increase system cost |
| 4          | Safety         | Datum | Used as reference design for comparison |
|            | Ease of use    | Datum | Baseline system performance considered standard |
|            | Portability    | Datum | Mobility and size considered average reference |
|            | Use of standard| Datum | Standard components used as baseline comparison |
|            | Cost           | Datum | Reference cost used for comparison with other designs |
| 5          | Safety         | -9    | Camera detection requires image processing and may delay fire detection |
|            | Ease of use    | -7    | Programming and calibration are more complex than datum design |
|            | Portability    | -5    | UAV or advanced mechanism increases system complexity and size |
|            | Use of standard| -6    | Some components are specialized and not commonly used |
|            | Cost           | 6     | Some parts like DC motor and plastic frame reduce cost compared to datum |

# 5.2 SELECTED DESIGN


# 5.3 PRODUCT ARCHITECTURE

# 5.4 FUNCTION CLUSTERING
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e3859f8e-6425-424a-8c67-5d16ebf9dd29" />
#  5.5 SUBSYSTEM LIST

| SL.NO | SUBSYSTEM         |
|-------|-------------------|
| 1     | Fire Unit         |
| 2     | Processing Unit   |
| 3     | Mobility Unit     |
| 4     | Extinguishing Unit|

# 5.6 INTERACTION BETWEEN SUBSYSTEMS
### 5.6.1
|Subsystem 1|Subsystem 2|Subsystem 3| Subsystem 4|
|-----------|-----------|-----------|------------|
|Spatial|✅||✅|
|Data|✅|✅|✅|
|Material|||

### 5.6.2 
|Subsystem 2|Subsystem 1|Subsystem 3| Subsystem 4|
|-----------|-----------|-----------|------------|
|Spatial|✅|✅|✅|
|Data|✅|✅|✅|
|Material||||

### 5.6.3 
|Subsystem 3|Subsystem 1|Subsystem 2| Subsystem 4|
|-----------|-----------|-----------|------------|
|Spatial||✅|✅|
|Data|✅|✅|✅|
|Material||||

### 5.6.4 
|Subsystem 4|Subsystem 1|Subsystem 2| Subsystem 3|
|-----------|-----------|-----------|------------|
|Spatial||✅|✅|
|Data|✅|✅|✅|
|Material||||