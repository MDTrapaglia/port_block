# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4436
- Unique source IPs: 2447
- Unique countries/cities (24h): 260
- Unique destination ports: 2561

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 98 | 2.2% |
| 2 | `22` | 55 | 1.2% |
| 3 | `8080` | 39 | 0.9% |
| 4 | `1433` | 39 | 0.9% |
| 5 | `3389` | 32 | 0.7% |
| 6 | `5060` | 27 | 0.6% |
| 7 | `8443` | 25 | 0.6% |
| 8 | `53` | 25 | 0.6% |
| 9 | `3306` | 21 | 0.5% |
| 10 | `8888` | 16 | 0.4% |
| 11 | `161` | 15 | 0.3% |
| 12 | `8000` | 15 | 0.3% |
| 13 | `10001` | 15 | 0.3% |
| 14 | `25` | 15 | 0.3% |
| 15 | `1723` | 14 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4006 | 90.3% |
| 2 | `UDP` | 421 | 9.5% |
| 3 | `47` | 5 | 0.1% |
| 4 | `132` | 4 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.120` | 155 | 3.5% |
| 2 | `64.188.119.205` | 73 | 1.6% |
| 3 | `57.144.102.141` | 21 | 0.5% |
| 4 | `57.144.103.32` | 20 | 0.5% |
| 5 | `96.17.164.201` | 20 | 0.5% |
| 6 | `204.8.237.127` | 15 | 0.3% |
| 7 | `66.132.224.40` | 14 | 0.3% |
| 8 | `66.132.224.32` | 14 | 0.3% |
| 9 | `66.132.224.44` | 14 | 0.3% |
| 10 | `18.217.208.51` | 13 | 0.3% |
| 11 | `85.217.140.18` | 13 | 0.3% |
| 12 | `66.132.224.39` | 13 | 0.3% |
| 13 | `85.217.140.33` | 13 | 0.3% |
| 14 | `66.132.224.42` | 13 | 0.3% |
| 15 | `216.180.246.182` | 13 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3860 | 96.4% |
| 2 | `ACK+FIN+PSH` | 103 | 2.6% |
| 3 | `ACK+PSH` | 24 | 0.6% |
| 4 | `ACK+FIN` | 13 | 0.3% |
| 5 | `SYN+ECE+CWR` | 6 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4436 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.120` -> `8291` | 10 | 0.2% |
| 2 | `216.180.246.120` -> `8428` | 9 | 0.2% |
| 3 | `78.84.151.172` -> `23` | 8 | 0.2% |
| 4 | `216.180.246.120` -> `8300` | 8 | 0.2% |
| 5 | `216.180.246.120` -> `8546` | 8 | 0.2% |
| 6 | `216.180.246.182` -> `9009` | 8 | 0.2% |
| 7 | `216.180.246.120` -> `8112` | 7 | 0.2% |
| 8 | `216.180.246.120` -> `8120` | 7 | 0.2% |
| 9 | `216.180.246.120` -> `8128` | 7 | 0.2% |
| 10 | `23.212.49.17` -> `53570` | 7 | 0.2% |
| 11 | `17.250.105.11` -> `57451` | 6 | 0.1% |
| 12 | `216.180.246.120` -> `8140` | 6 | 0.1% |
| 13 | `216.180.246.120` -> `8188` | 6 | 0.1% |
| 14 | `2.19.46.135` -> `55000` | 6 | 0.1% |
| 15 | `216.180.246.120` -> `8283` | 6 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-18 04:00:00:00 | 134 | 3.0% |
| 2026-12-18 05:00:00:00 | 181 | 4.1% |
| 2026-12-18 06:00:00:00 | 178 | 4.0% |
| 2026-12-18 07:00:00:00 | 180 | 4.1% |
| 2026-12-18 08:00:00:00 | 188 | 4.2% |
| 2026-12-18 09:00:00:00 | 181 | 4.1% |
| 2026-12-18 10:00:00:00 | 180 | 4.1% |
| 2026-12-18 11:00:00:00 | 179 | 4.0% |
| 2026-12-18 12:00:00:00 | 180 | 4.1% |
| 2026-12-18 13:00:00:00 | 179 | 4.0% |
| 2026-12-18 14:00:00:00 | 180 | 4.1% |
| 2026-12-18 15:00:00:00 | 180 | 4.1% |
| 2026-12-18 16:00:00:00 | 181 | 4.1% |
| 2026-12-18 17:00:00:00 | 181 | 4.1% |
| 2026-12-18 18:00:00:00 | 179 | 4.0% |
| 2026-12-18 19:00:00:00 | 180 | 4.1% |
| 2026-12-18 20:00:00:00 | 193 | 4.4% |
| 2026-12-18 21:00:00:00 | 223 | 5.0% |
| 2026-12-18 22:00:00:00 | 181 | 4.1% |
| 2026-12-18 23:00:00:00 | 190 | 4.3% |
| 2026-12-19 00:00:00:00 | 197 | 4.4% |
| 2026-12-19 01:00:00:00 | 199 | 4.5% |
| 2026-12-19 02:00:00:00 | 181 | 4.1% |
| 2026-12-19 03:00:00:00 | 186 | 4.2% |
| 2026-12-19 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 168 | 39.6% |
| 2 | Frankfurt am Main, Germany | 73 | 17.2% |
| 3 | Ann Arbor, United States | 68 | 16.0% |
| 4 | El Talar, Argentina | 41 | 9.7% |
| 5 | Gravelines, France | 26 | 6.1% |
| 6 | Buenos Aires, Argentina | 20 | 4.7% |
| 7 | Piscataway, United States | 15 | 3.5% |
| 8 | Dublin, United States | 13 | 3.1% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.120` | 155 | 36.6% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `64.188.119.205` | 73 | 17.2% | Germany / Hesse / Frankfurt am Main / Xorek.Cloud Frankfurt | No apparent signal |
| 3 | `57.144.102.141` | 21 | 5.0% | Argentina / Buenos Aires / El Talar / Facebook, Inc | No apparent signal |
| 4 | `57.144.103.32` | 20 | 4.7% | Argentina / Buenos Aires / El Talar / Meta Platforms Ireland Limited | No apparent signal |
| 5 | `96.17.164.201` | 20 | 4.7% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. | CDN/Edge (akamai) |
| 6 | `204.8.237.127` | 15 | 3.5% | United States / New Jersey / Piscataway / HYAS | No apparent signal |
| 7 | `66.132.224.40` | 14 | 3.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 8 | `66.132.224.32` | 14 | 3.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 9 | `66.132.224.44` | 14 | 3.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `18.217.208.51` | 13 | 3.1% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `85.217.140.18` | 13 | 3.1% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 12 | `66.132.224.39` | 13 | 3.1% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 13 | `85.217.140.33` | 13 | 3.1% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 14 | `66.132.224.42` | 13 | 3.1% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 15 | `216.180.246.182` | 13 | 3.1% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.120` | 155 | 77.1% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `96.17.164.201` | 20 | 10.0% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. |
| 3 | `18.217.208.51` | 13 | 6.5% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 4 | `216.180.246.182` | 13 | 6.5% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
