# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4329
- Unique source IPs: 2387
- Unique countries/cities (24h): 241
- Unique destination ports: 2347

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 70 | 1.6% |
| 2 | `22` | 59 | 1.4% |
| 3 | `8080` | 48 | 1.1% |
| 4 | `3389` | 44 | 1.0% |
| 5 | `5060` | 31 | 0.7% |
| 6 | `623` | 26 | 0.6% |
| 7 | `3306` | 25 | 0.6% |
| 8 | `8443` | 24 | 0.6% |
| 9 | `53` | 24 | 0.6% |
| 10 | `8000` | 24 | 0.6% |
| 11 | `8081` | 23 | 0.5% |
| 12 | `6379` | 21 | 0.5% |
| 13 | `1723` | 18 | 0.4% |
| 14 | `5900` | 18 | 0.4% |
| 15 | `8888` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3869 | 89.4% |
| 2 | `UDP` | 454 | 10.5% |
| 3 | `132` | 3 | 0.1% |
| 4 | `47` | 2 | 0.0% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `193.47.62.123` | 548 | 12.7% |
| 2 | `141.255.160.226` | 20 | 0.5% |
| 3 | `159.65.239.202` | 18 | 0.4% |
| 4 | `204.8.237.123` | 15 | 0.3% |
| 5 | `66.198.121.102` | 15 | 0.3% |
| 6 | `18.221.179.104` | 14 | 0.3% |
| 7 | `57.144.103.32` | 14 | 0.3% |
| 8 | `85.217.140.23` | 14 | 0.3% |
| 9 | `85.217.140.32` | 13 | 0.3% |
| 10 | `85.217.140.22` | 13 | 0.3% |
| 11 | `98.90.43.197` | 13 | 0.3% |
| 12 | `100.49.117.77` | 12 | 0.3% |
| 13 | `100.28.153.226` | 12 | 0.3% |
| 14 | `85.217.140.30` | 12 | 0.3% |
| 15 | `3.131.24.55` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3813 | 98.6% |
| 2 | `ACK+FIN+PSH` | 29 | 0.7% |
| 3 | `ACK+PSH` | 16 | 0.4% |
| 4 | `ACK+FIN` | 6 | 0.2% |
| 5 | `SYN+ECE+CWR` | 4 | 0.1% |
| 6 | `ACK` | 1 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4327 | 100.0% |
| 2 | `wlan0` | 2 | 0.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `66.198.121.102` -> `623` | 15 | 0.3% |
| 2 | `195.211.191.112` -> `623` | 7 | 0.2% |
| 3 | `45.198.224.251` -> `53` | 6 | 0.1% |
| 4 | `157.240.254.60` -> `53400` | 6 | 0.1% |
| 5 | `57.144.103.32` -> `63388` | 6 | 0.1% |
| 6 | `151.243.11.230` -> `53` | 5 | 0.1% |
| 7 | `77.239.124.145` -> `22` | 5 | 0.1% |
| 8 | `35.210.218.50` -> `11288` | 5 | 0.1% |
| 9 | `2.23.164.180` -> `50549` | 5 | 0.1% |
| 10 | `100.57.40.96` -> `36868` | 5 | 0.1% |
| 11 | `77.239.124.26` -> `1723` | 4 | 0.1% |
| 12 | `178.20.210.152` -> `1723` | 4 | 0.1% |
| 13 | `117.27.135.89` -> `8000` | 4 | 0.1% |
| 14 | `178.156.193.47` -> `3389` | 4 | 0.1% |
| 15 | `104.234.112.251` -> `1900` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-29 04:00:00:00 | 133 | 3.1% |
| 2026-12-29 05:00:00:00 | 181 | 4.2% |
| 2026-12-29 06:00:00:00 | 180 | 4.2% |
| 2026-12-29 07:00:00:00 | 182 | 4.2% |
| 2026-12-29 08:00:00:00 | 181 | 4.2% |
| 2026-12-29 09:00:00:00 | 182 | 4.2% |
| 2026-12-29 10:00:00:00 | 181 | 4.2% |
| 2026-12-29 11:00:00:00 | 177 | 4.1% |
| 2026-12-29 12:00:00:00 | 183 | 4.2% |
| 2026-12-29 13:00:00:00 | 190 | 4.4% |
| 2026-12-29 14:00:00:00 | 179 | 4.1% |
| 2026-12-29 15:00:00:00 | 182 | 4.2% |
| 2026-12-29 16:00:00:00 | 175 | 4.0% |
| 2026-12-29 17:00:00:00 | 181 | 4.2% |
| 2026-12-29 18:00:00:00 | 184 | 4.3% |
| 2026-12-29 19:00:00:00 | 179 | 4.1% |
| 2026-12-29 20:00:00:00 | 180 | 4.2% |
| 2026-12-29 21:00:00:00 | 173 | 4.0% |
| 2026-12-29 22:00:00:00 | 180 | 4.2% |
| 2026-12-29 23:00:00:00 | 180 | 4.2% |
| 2026-12-30 00:00:00:00 | 179 | 4.1% |
| 2026-12-30 01:00:00:00 | 180 | 4.2% |
| 2026-12-30 02:00:00:00 | 181 | 4.2% |
| 2026-12-30 03:00:00:00 | 178 | 4.1% |
| 2026-12-30 04:00:00:00 | 47 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Andorra la Vella, Andorra | 548 | 73.7% |
| 2 | Gravelines, France | 52 | 7.0% |
| 3 | Ashburn, United States | 37 | 5.0% |
| 4 | Dublin, United States | 25 | 3.4% |
| 5 | Zurich, Switzerland | 20 | 2.7% |
| 6 | North Bergen, United States | 18 | 2.4% |
| 7 | Piscataway, United States | 15 | 2.0% |
| 8 | Denver, United States | 15 | 2.0% |
| 9 | El Talar, Argentina | 14 | 1.9% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `193.47.62.123` | 548 | 73.7% | Andorra / Andorra la Vella / Andorra la Vella / BestDC Limited | No apparent signal |
| 2 | `141.255.160.226` | 20 | 2.7% | Switzerland / Zurich / Zurich / Clientid3386 | No apparent signal |
| 3 | `159.65.239.202` | 18 | 2.4% | United States / New Jersey / North Bergen / DigitalOcean, LLC | Hosting/Cloud (digitalocean) |
| 4 | `204.8.237.123` | 15 | 2.0% | United States / New Jersey / Piscataway / HYAS | No apparent signal |
| 5 | `66.198.121.102` | 15 | 2.0% | United States / Colorado / Denver / TATA Communications | Hosting/Cloud (colo) |
| 6 | `18.221.179.104` | 14 | 1.9% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 7 | `57.144.103.32` | 14 | 1.9% | Argentina / Buenos Aires / El Talar / Meta Platforms Ireland Limited | No apparent signal |
| 8 | `85.217.140.23` | 14 | 1.9% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 9 | `85.217.140.32` | 13 | 1.7% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 10 | `85.217.140.22` | 13 | 1.7% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 11 | `98.90.43.197` | 13 | 1.7% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 12 | `100.49.117.77` | 12 | 1.6% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 13 | `100.28.153.226` | 12 | 1.6% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 14 | `85.217.140.30` | 12 | 1.6% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 15 | `3.131.24.55` | 11 | 1.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `159.65.239.202` | 18 | 18.9% | Hosting/Cloud (digitalocean) | United States / New Jersey / North Bergen / DigitalOcean, LLC |
| 2 | `66.198.121.102` | 15 | 15.8% | Hosting/Cloud (colo) | United States / Colorado / Denver / TATA Communications |
| 3 | `18.221.179.104` | 14 | 14.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 4 | `98.90.43.197` | 13 | 13.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 5 | `100.49.117.77` | 12 | 12.6% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 6 | `100.28.153.226` | 12 | 12.6% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 7 | `3.131.24.55` | 11 | 11.6% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
