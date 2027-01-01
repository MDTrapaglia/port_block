# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4336
- Unique source IPs: 2710
- Unique countries/cities (24h): 249
- Unique destination ports: 2332

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 64 | 1.5% |
| 2 | `22` | 63 | 1.5% |
| 3 | `8080` | 40 | 0.9% |
| 4 | `8443` | 32 | 0.7% |
| 5 | `5060` | 29 | 0.7% |
| 6 | `53` | 26 | 0.6% |
| 7 | `3389` | 26 | 0.6% |
| 8 | `8888` | 24 | 0.6% |
| 9 | `9200` | 23 | 0.5% |
| 10 | `27017` | 22 | 0.5% |
| 11 | `5432` | 22 | 0.5% |
| 12 | `1433` | 20 | 0.5% |
| 13 | `8081` | 20 | 0.5% |
| 14 | `3306` | 19 | 0.4% |
| 15 | `8000` | 19 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3826 | 88.2% |
| 2 | `UDP` | 499 | 11.5% |
| 3 | `132` | 5 | 0.1% |
| 4 | `47` | 5 | 0.1% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.138` | 137 | 3.2% |
| 2 | `85.217.140.33` | 16 | 0.4% |
| 3 | `57.144.207.32` | 15 | 0.3% |
| 4 | `86.54.31.44` | 13 | 0.3% |
| 5 | `31.184.195.246` | 13 | 0.3% |
| 6 | `18.190.15.50` | 13 | 0.3% |
| 7 | `57.144.103.32` | 13 | 0.3% |
| 8 | `185.224.128.16` | 12 | 0.3% |
| 9 | `18.217.208.51` | 12 | 0.3% |
| 10 | `149.154.166.110` | 12 | 0.3% |
| 11 | `45.194.92.178` | 11 | 0.3% |
| 12 | `3.147.122.184` | 11 | 0.3% |
| 13 | `3.15.230.87` | 11 | 0.3% |
| 14 | `18.119.209.50` | 11 | 0.3% |
| 15 | `18.221.179.104` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3780 | 98.8% |
| 2 | `ACK+PSH` | 20 | 0.5% |
| 3 | `ACK+FIN` | 12 | 0.3% |
| 4 | `SYN+ECE+CWR` | 9 | 0.2% |
| 5 | `ACK+FIN+PSH` | 5 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4336 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.138` -> `23325` | 12 | 0.3% |
| 2 | `216.180.246.138` -> `24442` | 10 | 0.2% |
| 3 | `216.180.246.138` -> `24000` | 9 | 0.2% |
| 4 | `216.180.246.138` -> `25001` | 9 | 0.2% |
| 5 | `77.239.124.145` -> `22` | 8 | 0.2% |
| 6 | `216.180.246.138` -> `24032` | 8 | 0.2% |
| 7 | `216.180.246.138` -> `25000` | 8 | 0.2% |
| 8 | `216.180.246.138` -> `25463` | 7 | 0.2% |
| 9 | `172.117.87.138` -> `7680` | 6 | 0.1% |
| 10 | `216.180.246.138` -> `23455` | 6 | 0.1% |
| 11 | `216.180.246.138` -> `25010` | 6 | 0.1% |
| 12 | `216.180.246.138` -> `25500` | 6 | 0.1% |
| 13 | `216.180.246.138` -> `26001` | 6 | 0.1% |
| 14 | `62.60.130.15` -> `34567` | 5 | 0.1% |
| 15 | `178.20.210.152` -> `1723` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-31 04:00:00:00 | 134 | 3.1% |
| 2026-12-31 05:00:00:00 | 180 | 4.2% |
| 2026-12-31 06:00:00:00 | 180 | 4.2% |
| 2026-12-31 07:00:00:00 | 180 | 4.2% |
| 2026-12-31 08:00:00:00 | 180 | 4.2% |
| 2026-12-31 09:00:00:00 | 177 | 4.1% |
| 2026-12-31 10:00:00:00 | 182 | 4.2% |
| 2026-12-31 11:00:00:00 | 182 | 4.2% |
| 2026-12-31 12:00:00:00 | 175 | 4.0% |
| 2026-12-31 13:00:00:00 | 182 | 4.2% |
| 2026-12-31 14:00:00:00 | 181 | 4.2% |
| 2026-12-31 15:00:00:00 | 180 | 4.2% |
| 2026-12-31 16:00:00:00 | 181 | 4.2% |
| 2026-12-31 17:00:00:00 | 175 | 4.0% |
| 2026-12-31 18:00:00:00 | 183 | 4.2% |
| 2026-12-31 19:00:00:00 | 186 | 4.3% |
| 2026-12-31 20:00:00:00 | 179 | 4.1% |
| 2026-12-31 21:00:00:00 | 181 | 4.2% |
| 2026-12-31 22:00:00:00 | 192 | 4.4% |
| 2026-12-31 23:00:00:00 | 180 | 4.2% |
| 2027-01-01 00:00:00:00 | 181 | 4.2% |
| 2027-01-01 01:00:00:00 | 179 | 4.1% |
| 2027-01-01 02:00:00:00 | 181 | 4.2% |
| 2027-01-01 03:00:00:00 | 180 | 4.2% |
| 2027-01-01 04:00:00:00 | 44 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 137 | 44.1% |
| 2 | Dublin, United States | 58 | 18.6% |
| 3 | El Talar, Argentina | 28 | 9.0% |
| 4 | Amsterdam, The Netherlands | 25 | 8.0% |
| 5 | Gravelines, France | 16 | 5.1% |
| 6 | St Petersburg, Russia | 13 | 4.2% |
| 7 | Amsterdam, Netherlands | 12 | 3.9% |
| 8 | Toronto, Canada | 11 | 3.5% |
| 9 | Columbus, United States | 11 | 3.5% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.138` | 137 | 44.1% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `85.217.140.33` | 16 | 5.1% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 3 | `57.144.207.32` | 15 | 4.8% | Argentina / Buenos Aires / El Talar / Facebook, Inc | No apparent signal |
| 4 | `86.54.31.44` | 13 | 4.2% | The Netherlands / North Holland / Amsterdam / MISTRAL | No apparent signal |
| 5 | `31.184.195.246` | 13 | 4.2% | Russia / St.-Petersburg / St Petersburg / PIN DC | No apparent signal |
| 6 | `18.190.15.50` | 13 | 4.2% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 7 | `57.144.103.32` | 13 | 4.2% | Argentina / Buenos Aires / El Talar / Meta Platforms Ireland Limited | No apparent signal |
| 8 | `185.224.128.16` | 12 | 3.9% | The Netherlands / North Holland / Amsterdam / Alsycon B.V | No apparent signal |
| 9 | `18.217.208.51` | 12 | 3.9% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `149.154.166.110` | 12 | 3.9% | Netherlands / North Holland / Amsterdam / Telegram Messenger Amsterdam Network | No apparent signal |
| 11 | `45.194.92.178` | 11 | 3.5% | Canada / Ontario / Toronto / East Coast Host | No apparent signal |
| 12 | `3.147.122.184` | 11 | 3.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 13 | `3.15.230.87` | 11 | 3.5% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 14 | `18.119.209.50` | 11 | 3.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `18.221.179.104` | 11 | 3.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.138` | 137 | 66.5% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `18.190.15.50` | 13 | 6.3% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 3 | `18.217.208.51` | 12 | 5.8% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 4 | `3.147.122.184` | 11 | 5.3% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 5 | `3.15.230.87` | 11 | 5.3% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |
| 6 | `18.119.209.50` | 11 | 5.3% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 7 | `18.221.179.104` | 11 | 5.3% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
