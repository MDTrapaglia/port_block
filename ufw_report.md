# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 3016
- Unique source IPs: 1963
- Unique countries/cities (24h): 213
- Unique destination ports: 1630

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 55 | 1.8% |
| 2 | `22` | 46 | 1.5% |
| 3 | `53` | 27 | 0.9% |
| 4 | `8080` | 26 | 0.9% |
| 5 | `8443` | 25 | 0.8% |
| 6 | `161` | 22 | 0.7% |
| 7 | `5060` | 21 | 0.7% |
| 8 | `3389` | 20 | 0.7% |
| 9 | `3306` | 20 | 0.7% |
| 10 | `8000` | 18 | 0.6% |
| 11 | `8081` | 17 | 0.6% |
| 12 | `110` | 17 | 0.6% |
| 13 | `1433` | 16 | 0.5% |
| 14 | `21` | 16 | 0.5% |
| 15 | `1723` | 16 | 0.5% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 2674 | 88.7% |
| 2 | `UDP` | 337 | 11.2% |
| 3 | `132` | 3 | 0.1% |
| 4 | `47` | 2 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.115` | 160 | 5.3% |
| 2 | `104.234.112.190` | 27 | 0.9% |
| 3 | `149.154.166.110` | 11 | 0.4% |
| 4 | `18.217.208.51` | 10 | 0.3% |
| 5 | `3.83.245.221` | 10 | 0.3% |
| 6 | `100.50.17.159` | 9 | 0.3% |
| 7 | `66.132.159.176` | 9 | 0.3% |
| 8 | `204.8.237.123` | 8 | 0.3% |
| 9 | `3.131.24.55` | 8 | 0.3% |
| 10 | `185.242.226.9` | 8 | 0.3% |
| 11 | `3.15.230.87` | 8 | 0.3% |
| 12 | `149.33.22.121` | 8 | 0.3% |
| 13 | `85.217.140.1` | 7 | 0.2% |
| 14 | `85.217.140.5` | 7 | 0.2% |
| 15 | `18.221.179.104` | 7 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 2644 | 98.9% |
| 2 | `ACK+PSH` | 12 | 0.4% |
| 3 | `ACK+FIN` | 11 | 0.4% |
| 4 | `SYN+ECE+CWR` | 4 | 0.1% |
| 5 | `ACK+FIN+PSH` | 3 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 3014 | 99.9% |
| 2 | `wlan0` | 2 | 0.1% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.115` -> `110` | 10 | 0.3% |
| 2 | `216.180.246.115` -> `2087` | 10 | 0.3% |
| 3 | `216.180.246.115` -> `21` | 8 | 0.3% |
| 4 | `216.180.246.115` -> `2096` | 8 | 0.3% |
| 5 | `216.180.246.115` -> `9223` | 8 | 0.3% |
| 6 | `216.180.246.115` -> `22` | 7 | 0.2% |
| 7 | `216.180.246.115` -> `81` | 7 | 0.2% |
| 8 | `216.180.246.115` -> `143` | 7 | 0.2% |
| 9 | `216.180.246.115` -> `993` | 7 | 0.2% |
| 10 | `216.180.246.115` -> `2083` | 7 | 0.2% |
| 11 | `216.180.246.115` -> `8085` | 7 | 0.2% |
| 12 | `216.180.246.115` -> `9000` | 7 | 0.2% |
| 13 | `216.180.246.115` -> `23` | 6 | 0.2% |
| 14 | `216.180.246.115` -> `554` | 6 | 0.2% |
| 15 | `216.180.246.115` -> `2000` | 6 | 0.2% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-28 11:00:00:00 | 75 | 2.5% |
| 2026-12-28 12:00:00:00 | 178 | 5.9% |
| 2026-12-28 13:00:00:00 | 181 | 6.0% |
| 2026-12-28 14:00:00:00 | 178 | 5.9% |
| 2026-12-28 15:00:00:00 | 180 | 6.0% |
| 2026-12-28 16:00:00:00 | 182 | 6.0% |
| 2026-12-28 17:00:00:00 | 176 | 5.8% |
| 2026-12-28 18:00:00:00 | 184 | 6.1% |
| 2026-12-28 19:00:00:00 | 181 | 6.0% |
| 2026-12-28 20:00:00:00 | 179 | 5.9% |
| 2026-12-28 21:00:00:00 | 179 | 5.9% |
| 2026-12-28 22:00:00:00 | 193 | 6.4% |
| 2026-12-28 23:00:00:00 | 178 | 5.9% |
| 2026-12-29 00:00:00:00 | 182 | 6.0% |
| 2026-12-29 01:00:00:00 | 182 | 6.0% |
| 2026-12-29 02:00:00:00 | 180 | 6.0% |
| 2026-12-29 03:00:00:00 | 181 | 6.0% |
| 2026-12-29 04:00:00:00 | 47 | 1.6% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 160 | 53.9% |
| 2 | São Paulo, Brazil | 35 | 11.8% |
| 3 | Dublin, United States | 25 | 8.4% |
| 4 | Ashburn, United States | 19 | 6.4% |
| 5 | Amsterdam, Netherlands | 11 | 3.7% |
| 6 | Ann Arbor, United States | 9 | 3.0% |
| 7 | Piscataway, United States | 8 | 2.7% |
| 8 | Amsterdam, The Netherlands | 8 | 2.7% |
| 9 | Columbus, United States | 8 | 2.7% |
| 10 | Paris, France | 7 | 2.4% |
| 11 | Gravelines, France | 7 | 2.4% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.115` | 160 | 53.9% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `104.234.112.190` | 27 | 9.1% | Brazil / São Paulo / São Paulo / EMBNEX, LLC | No apparent signal |
| 3 | `149.154.166.110` | 11 | 3.7% | Netherlands / North Holland / Amsterdam / Telegram Messenger Amsterdam Network | No apparent signal |
| 4 | `18.217.208.51` | 10 | 3.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 5 | `3.83.245.221` | 10 | 3.4% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 6 | `100.50.17.159` | 9 | 3.0% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 7 | `66.132.159.176` | 9 | 3.0% | United States / Michigan / Ann Arbor / Censys, Inc. | No apparent signal |
| 8 | `204.8.237.123` | 8 | 2.7% | United States / New Jersey / Piscataway / HYAS | No apparent signal |
| 9 | `3.131.24.55` | 8 | 2.7% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `185.242.226.9` | 8 | 2.7% | The Netherlands / North Holland / Amsterdam / AI Spera | No apparent signal |
| 11 | `3.15.230.87` | 8 | 2.7% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 12 | `149.33.22.121` | 8 | 2.7% | Brazil / São Paulo / São Paulo / 3NT SOLUTIONS LLP | No apparent signal |
| 13 | `85.217.140.1` | 7 | 2.4% | France / Île-de-France / Paris / Modat B.V | No apparent signal |
| 14 | `85.217.140.5` | 7 | 2.4% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 15 | `18.221.179.104` | 7 | 2.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.115` | 160 | 75.5% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `18.217.208.51` | 10 | 4.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 3 | `3.83.245.221` | 10 | 4.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `100.50.17.159` | 9 | 4.2% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 5 | `3.131.24.55` | 8 | 3.8% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `3.15.230.87` | 8 | 3.8% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |
| 7 | `18.221.179.104` | 7 | 3.3% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
