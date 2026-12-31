# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4358
- Unique source IPs: 2457
- Unique countries/cities (24h): 268
- Unique destination ports: 2004

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `22` | 89 | 2.0% |
| 2 | `23` | 83 | 1.9% |
| 3 | `8080` | 64 | 1.5% |
| 4 | `3389` | 33 | 0.8% |
| 5 | `5060` | 33 | 0.8% |
| 6 | `161` | 31 | 0.7% |
| 7 | `8443` | 30 | 0.7% |
| 8 | `623` | 27 | 0.6% |
| 9 | `3306` | 26 | 0.6% |
| 10 | `8000` | 25 | 0.6% |
| 11 | `53` | 23 | 0.5% |
| 12 | `8888` | 23 | 0.5% |
| 13 | `1433` | 23 | 0.5% |
| 14 | `123` | 21 | 0.5% |
| 15 | `6379` | 21 | 0.5% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3853 | 88.4% |
| 2 | `UDP` | 495 | 11.4% |
| 3 | `132` | 5 | 0.1% |
| 4 | `47` | 3 | 0.1% |
| 5 | `4` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.170` | 258 | 5.9% |
| 2 | `45.194.92.195` | 30 | 0.7% |
| 3 | `204.8.237.123` | 19 | 0.4% |
| 4 | `85.217.140.0` | 17 | 0.4% |
| 5 | `186.241.76.176` | 16 | 0.4% |
| 6 | `85.217.140.33` | 15 | 0.3% |
| 7 | `66.198.121.102` | 15 | 0.3% |
| 8 | `141.98.83.48` | 14 | 0.3% |
| 9 | `3.131.24.55` | 14 | 0.3% |
| 10 | `18.190.15.50` | 14 | 0.3% |
| 11 | `100.49.117.77` | 13 | 0.3% |
| 12 | `18.221.179.104` | 13 | 0.3% |
| 13 | `45.194.92.178` | 13 | 0.3% |
| 14 | `18.119.209.50` | 13 | 0.3% |
| 15 | `86.54.31.36` | 13 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3799 | 98.6% |
| 2 | `ACK+FIN+PSH` | 31 | 0.8% |
| 3 | `ACK+PSH` | 15 | 0.4% |
| 4 | `SYN+ECE+CWR` | 4 | 0.1% |
| 5 | `ACK+FIN` | 4 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4356 | 100.0% |
| 2 | `wlan0` | 2 | 0.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `66.198.121.102` -> `623` | 15 | 0.3% |
| 2 | `216.180.246.170` -> `50100` | 14 | 0.3% |
| 3 | `216.180.246.170` -> `44444` | 12 | 0.3% |
| 4 | `216.180.246.170` -> `51523` | 12 | 0.3% |
| 5 | `216.180.246.170` -> `32400` | 11 | 0.3% |
| 6 | `216.180.246.170` -> `49154` | 11 | 0.3% |
| 7 | `216.180.246.170` -> `49155` | 11 | 0.3% |
| 8 | `216.180.246.170` -> `50002` | 11 | 0.3% |
| 9 | `216.180.246.170` -> `51007` | 11 | 0.3% |
| 10 | `77.239.124.145` -> `22` | 10 | 0.2% |
| 11 | `216.180.246.170` -> `44441` | 10 | 0.2% |
| 12 | `216.180.246.170` -> `50011` | 10 | 0.2% |
| 13 | `216.180.246.170` -> `50013` | 10 | 0.2% |
| 14 | `216.180.246.170` -> `51002` | 10 | 0.2% |
| 15 | `216.180.246.170` -> `42443` | 9 | 0.2% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-30 04:00:00:00 | 141 | 3.2% |
| 2026-12-30 05:00:00:00 | 180 | 4.1% |
| 2026-12-30 06:00:00:00 | 177 | 4.1% |
| 2026-12-30 07:00:00:00 | 182 | 4.2% |
| 2026-12-30 08:00:00:00 | 176 | 4.0% |
| 2026-12-30 09:00:00:00 | 183 | 4.2% |
| 2026-12-30 10:00:00:00 | 181 | 4.2% |
| 2026-12-30 11:00:00:00 | 190 | 4.4% |
| 2026-12-30 12:00:00:00 | 181 | 4.2% |
| 2026-12-30 13:00:00:00 | 182 | 4.2% |
| 2026-12-30 14:00:00:00 | 178 | 4.1% |
| 2026-12-30 15:00:00:00 | 181 | 4.2% |
| 2026-12-30 16:00:00:00 | 181 | 4.2% |
| 2026-12-30 17:00:00:00 | 180 | 4.1% |
| 2026-12-30 18:00:00:00 | 178 | 4.1% |
| 2026-12-30 19:00:00:00 | 178 | 4.1% |
| 2026-12-30 20:00:00:00 | 181 | 4.2% |
| 2026-12-30 21:00:00:00 | 182 | 4.2% |
| 2026-12-30 22:00:00:00 | 185 | 4.2% |
| 2026-12-30 23:00:00:00 | 180 | 4.1% |
| 2026-12-31 00:00:00:00 | 180 | 4.1% |
| 2026-12-31 01:00:00:00 | 179 | 4.1% |
| 2026-12-31 02:00:00:00 | 196 | 4.5% |
| 2026-12-31 03:00:00:00 | 180 | 4.1% |
| 2026-12-31 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 258 | 54.1% |
| 2 | Dublin, United States | 54 | 11.3% |
| 3 | Toronto, Canada | 43 | 9.0% |
| 4 | Gravelines, France | 32 | 6.7% |
| 5 | Piscataway, United States | 19 | 4.0% |
| 6 | Los Angeles, United States | 16 | 3.4% |
| 7 | Denver, United States | 15 | 3.1% |
| 8 | Panama City, Panama | 14 | 2.9% |
| 9 | Ashburn, United States | 13 | 2.7% |
| 10 | Amsterdam, The Netherlands | 13 | 2.7% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.170` | 258 | 54.1% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `45.194.92.195` | 30 | 6.3% | Canada / Ontario / Toronto / East Coast Host | No apparent signal |
| 3 | `204.8.237.123` | 19 | 4.0% | United States / New Jersey / Piscataway / HYAS | No apparent signal |
| 4 | `85.217.140.0` | 17 | 3.6% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 5 | `186.241.76.176` | 16 | 3.4% | United States / California / Los Angeles / Uscloud Inc | No apparent signal |
| 6 | `85.217.140.33` | 15 | 3.1% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 7 | `66.198.121.102` | 15 | 3.1% | United States / Colorado / Denver / TATA Communications | Hosting/Cloud (colo) |
| 8 | `141.98.83.48` | 14 | 2.9% | Panama / Provincia de Panamá / Panama City / GLOBALHOST | Hosting/Cloud (servers) |
| 9 | `3.131.24.55` | 14 | 2.9% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `18.190.15.50` | 14 | 2.9% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `100.49.117.77` | 13 | 2.7% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 12 | `18.221.179.104` | 13 | 2.7% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 13 | `45.194.92.178` | 13 | 2.7% | Canada / Ontario / Toronto / East Coast Host | No apparent signal |
| 14 | `18.119.209.50` | 13 | 2.7% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `86.54.31.36` | 13 | 2.7% | The Netherlands / North Holland / Amsterdam / ADSL: Circle IT Solutions Limited | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.170` | 258 | 72.9% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `66.198.121.102` | 15 | 4.2% | Hosting/Cloud (colo) | United States / Colorado / Denver / TATA Communications |
| 3 | `141.98.83.48` | 14 | 4.0% | Hosting/Cloud (servers) | Panama / Provincia de Panamá / Panama City / GLOBALHOST |
| 4 | `3.131.24.55` | 14 | 4.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 5 | `18.190.15.50` | 14 | 4.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `100.49.117.77` | 13 | 3.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 7 | `18.221.179.104` | 13 | 3.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 8 | `18.119.209.50` | 13 | 3.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
