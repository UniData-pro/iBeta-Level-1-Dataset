
iBeta Level 1 Dataset contains **real and presentation-attack videos** for face liveness detection. 50 people were filmed in **12 scenarios** – real face, 2D masks, a 3D mask and screen replays – that follow the attack types of **iBeta Level 1 (ISO/IEC 30107-3)** PAD testing. Use it to train anti-spoofing models and to test them before certification. – **[Get the full dataset](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1)**

## Example of the data
![](images/iBeta%20Level%201_collage%20A.png)

## Dataset at a glance
| | |
|---|---|
| Videos | 35,800 |
| People | 50 (716 videos per person) |
| Scenarios | 12: real + 11 attacks |
| Recording phones | Samsung Galaxy A53, OPPO A18, iPhone 14, Xiaomi Redmi Note 12 Pro+ |
| Video | MP4, ~5 s, vertical: 4K 2160×3840 (75%) and Full HD 1080×1920 (25%) |
| Conditions | 10 backgrounds + no background · full face, left, right · close and very close camera |

Every scenario was recorded in parallel on two phones.

## Attack scenarios
| # | Scenario | Videos |
|---|---|---|
| 1 | Real (bona fide), no attack | 11,000 |
| 2 | 2D printed mask on a table, not cut along the contour | 3,200 |
| 3 | 2D mask cut along the contour, wrapped around a cylinder | 3,200 |
| 4 | 2D mask worn by a person, eyes not cut | 3,200 |
| 5 | 2D mask worn by a person, eyes not cut, glasses on top | 1,600 |
| 6 | 2D mask worn by a person, cut-out eyes | 1,200 |
| 7 | 2D mask worn by a person, cut-out eyes, glasses on top | 1,200 |
| 8 | 3D volumetric mask on a table: nose, forehead, chin, shoulders | 3,200 |
| 9 | Replay on a monitor | 2,000 |
| 10 | Replay on a phone | 3,000 |
| 11 | Replay on a tablet | 1,000 |
| 12 | Replay on a laptop | 2,000 |

## Demographics (by person)
- **Gender:** male 26 (52%), female 24 (48%)
- **Ethnicity:** European 30 (60%), Asian 10 (20%), African 10 (20%)
- **Age:** 19–67 years, median 31
- **Appearance:** makeup, scars, piercings, beard, mustache, baldness – or none

![](images/iBeta%20Level%201_statistics.png)

## Metadata
| Field | Description |
|---|---|
| set_number | Person ID, 1–50 |
| attack_type, Name_of_the_attack | Scenario code 1–12 and its name, with the recording setup (device 1 or device 2) |
| Attribute | Attack variant: glasses, sunglasses, glossy or matte paper, or none |
| Background | Background ID: № 1–№ 10 or no background |
| Angle | Head angle: full face, left, right |
| Camera_position | Camera distance: close, very close |
| Recording_device_model | Phone that recorded the video |
| Model_of_the_demonstration_device | Phone, tablet, monitor or laptop used for a replay attack |
| Video_resolution | 2160×3840 or 1080×1920 |
| Peculiarities | Appearance features: makeup, scar, piercing, beard, mustache, bald or none |
| Age_at_time_of_shooting, Gender, Race | Age, gender and ethnicity of the person |

The preview CSV uses a simplified one-row-per-video format.

## 💵 Buy the Dataset
This is a limited preview: videos of one participant in 8 scenarios, with metadata in `iBeta_level_1.csv`. The full dataset is available under a commercial license – [contact us](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1).

## Use cases
- Training and benchmarking face liveness and PAD models
- Internal testing before iBeta Level 1 certification
- KYC and remote onboarding in banks and fintech
- Biometric access control

## How was the data collected?
Recorded by the UniData team in a rented studio; each scenario was filmed in parallel on two phones.

## Similar datasets
- [iBeta Level 2 Dataset](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1)
- [iBeta Kids Dataset](https://unidata.pro/datasets/ibeta-kids/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1)
- [Anti-Spoofing Real Videos Dataset](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1)
- [Synthetic Passports Dataset](https://unidata.pro/datasets/synthetic-passports/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1)

🌐 [UniData](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-1) provides high-quality datasets, data collection and annotation for AI/ML projects.
