# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 598
- Unique source IPs: 490
- Unique countries/cities (24h): 140
- Unique destination ports: 395

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 100 | 16.7% |
| 2 | `7000` | 9 | 1.5% |
| 3 | `8080` | 8 | 1.3% |
| 4 | `22` | 7 | 1.2% |
| 5 | `1433` | 5 | 0.8% |
| 6 | `1194` | 5 | 0.8% |
| 7 | `5060` | 5 | 0.8% |
| 8 | `8443` | 5 | 0.8% |
| 9 | `53` | 4 | 0.7% |
| 10 | `5432` | 4 | 0.7% |
| 11 | `7002` | 4 | 0.7% |
| 12 | `7010` | 4 | 0.7% |
| 13 | `2095` | 3 | 0.5% |
| 14 | `8090` | 3 | 0.5% |
| 15 | `3389` | 3 | 0.5% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 541 | 90.5% |
| 2 | `UDP` | 57 | 9.5% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `144.31.142.106` | 25 | 4.2% |
| 2 | `216.180.246.70` | 22 | 3.7% |
| 3 | `172.110.223.81` | 4 | 0.7% |
| 4 | `35.210.143.216` | 3 | 0.5% |
| 5 | `91.231.89.72` | 3 | 0.5% |
| 6 | `83.48.137.193` | 3 | 0.5% |
| 7 | `100.50.17.159` | 3 | 0.5% |
| 8 | `38.51.180.11` | 3 | 0.5% |
| 9 | `79.124.40.186` | 3 | 0.5% |
| 10 | `35.210.13.125` | 3 | 0.5% |
| 11 | `91.231.89.251` | 2 | 0.3% |
| 12 | `118.194.235.16` | 2 | 0.3% |
| 13 | `66.132.172.127` | 2 | 0.3% |
| 14 | `35.210.237.128` | 2 | 0.3% |
| 15 | `118.194.249.8` | 2 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 540 | 99.8% |
| 2 | `SYN+ECE+CWR` | 1 | 0.2% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 598 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.70` -> `7000` | 8 | 1.3% |
| 2 | `216.180.246.70` -> `7002` | 4 | 0.7% |
| 3 | `216.180.246.70` -> `7010` | 4 | 0.7% |
| 4 | `83.48.137.193` -> `23` | 3 | 0.5% |
| 5 | `38.51.180.11` -> `23` | 3 | 0.5% |
| 6 | `216.180.246.70` -> `7001` | 3 | 0.5% |
| 7 | `35.210.143.216` -> `8080` | 2 | 0.3% |
| 8 | `112.103.92.190` -> `23` | 2 | 0.3% |
| 9 | `35.210.17.199` -> `636` | 2 | 0.3% |
| 10 | `154.80.128.230` -> `2000` | 2 | 0.3% |
| 11 | `190.2.78.26` -> `23` | 2 | 0.3% |
| 12 | `119.99.255.56` -> `23` | 2 | 0.3% |
| 13 | `45.158.127.50` -> `830` | 2 | 0.3% |
| 14 | `104.234.112.200` -> `3000` | 2 | 0.3% |
| 15 | `103.225.70.52` -> `23` | 2 | 0.3% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-11-29 00:00:00:00 | 11 | 1.8% |
| 2026-11-29 01:00:00:00 | 182 | 30.4% |
| 2026-11-29 02:00:00:00 | 179 | 29.9% |
| 2026-11-29 03:00:00:00 | 179 | 29.9% |
| 2026-11-29 04:00:00:00 | 47 | 7.9% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Frankfurt am Main, Germany | 25 | 30.5% |
| 2 | Massy, France | 22 | 26.8% |
| 3 | Brussels, Belgium | 8 | 9.8% |
| 4 | Gravelines, France | 5 | 6.1% |
| 5 | Hong Kong, Hong Kong | 4 | 4.9% |
| 6 | Santa Coloma de Gramenet, Spain | 3 | 3.7% |
| 7 | Ashburn, United States | 3 | 3.7% |
| 8 | Hialeah, United States | 3 | 3.7% |
| 9 | Sopot, Bulgaria | 3 | 3.7% |
| 10 | Singapore, Singapore | 2 | 2.4% |
| 11 | Ann Arbor, United States | 2 | 2.4% |
| 12 | Seoul, South Korea | 2 | 2.4% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `144.31.142.106` | 25 | 30.5% | Germany / Hesse / Frankfurt am Main / Xorek.Cloud Frankfurt | No apparent signal |
| 2 | `216.180.246.70` | 22 | 26.8% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 3 | `172.110.223.81` | 4 | 4.9% | Hong Kong / Kowloon / Hong Kong / Dedires LLC | No apparent signal |
| 4 | `35.210.143.216` | 3 | 3.7% | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) | Hosting/Cloud (google cloud) |
| 5 | `91.231.89.72` | 3 | 3.7% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 6 | `83.48.137.193` | 3 | 3.7% | Spain / Catalonia / Santa Coloma de Gramenet / RIMA (Red IP Multi Acceso) | Hosting/Cloud (colo) |
| 7 | `100.50.17.159` | 3 | 3.7% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 8 | `38.51.180.11` | 3 | 3.7% | United States / Florida / Hialeah / Thunder Services and Solutions Corp | No apparent signal |
| 9 | `79.124.40.186` | 3 | 3.7% | Bulgaria / Plovdiv / Sopot / Tamatiya EOOD | No apparent signal |
| 10 | `35.210.13.125` | 3 | 3.7% | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) | Hosting/Cloud (google cloud) |
| 11 | `91.231.89.251` | 2 | 2.4% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 12 | `118.194.235.16` | 2 | 2.4% | Singapore / North West / Singapore / UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | No apparent signal |
| 13 | `66.132.172.127` | 2 | 2.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 14 | `35.210.237.128` | 2 | 2.4% | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) | Hosting/Cloud (google cloud) |
| 15 | `118.194.249.8` | 2 | 2.4% | South Korea / Seoul / Seoul / Ucloud Information Technology | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.70` | 22 | 61.1% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `35.210.143.216` | 3 | 8.3% | Hosting/Cloud (google cloud) | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) |
| 3 | `83.48.137.193` | 3 | 8.3% | Hosting/Cloud (colo) | Spain / Catalonia / Santa Coloma de Gramenet / RIMA (Red IP Multi Acceso) |
| 4 | `100.50.17.159` | 3 | 8.3% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 5 | `35.210.13.125` | 3 | 8.3% | Hosting/Cloud (google cloud) | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) |
| 6 | `35.210.237.128` | 2 | 5.6% | Hosting/Cloud (google cloud) | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
