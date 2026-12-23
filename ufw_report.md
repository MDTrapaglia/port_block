# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4369
- Unique source IPs: 2498
- Unique countries/cities (24h): 253
- Unique destination ports: 2695

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `22` | 70 | 1.6% |
| 2 | `23` | 70 | 1.6% |
| 3 | `1433` | 40 | 0.9% |
| 4 | `3389` | 35 | 0.8% |
| 5 | `7680` | 31 | 0.7% |
| 6 | `8080` | 29 | 0.7% |
| 7 | `53` | 27 | 0.6% |
| 8 | `5060` | 26 | 0.6% |
| 9 | `8443` | 26 | 0.6% |
| 10 | `3306` | 25 | 0.6% |
| 11 | `8081` | 21 | 0.5% |
| 12 | `88` | 17 | 0.4% |
| 13 | `8000` | 17 | 0.4% |
| 14 | `500` | 16 | 0.4% |
| 15 | `27017` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4008 | 91.7% |
| 2 | `UDP` | 347 | 7.9% |
| 3 | `47` | 5 | 0.1% |
| 4 | `132` | 4 | 0.1% |
| 5 | `2` | 3 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `194.180.48.122` | 196 | 4.5% |
| 2 | `152.234.232.242` | 41 | 0.9% |
| 3 | `45.198.224.125` | 15 | 0.3% |
| 4 | `66.132.224.40` | 15 | 0.3% |
| 5 | `66.132.224.46` | 13 | 0.3% |
| 6 | `69.222.187.248` | 13 | 0.3% |
| 7 | `3.131.24.55` | 12 | 0.3% |
| 8 | `85.217.140.30` | 12 | 0.3% |
| 9 | `66.132.224.43` | 12 | 0.3% |
| 10 | `66.132.224.38` | 12 | 0.3% |
| 11 | `91.230.168.142` | 11 | 0.3% |
| 12 | `91.230.168.129` | 11 | 0.3% |
| 13 | `66.132.224.44` | 11 | 0.3% |
| 14 | `91.231.89.205` | 11 | 0.3% |
| 15 | `195.184.76.89` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3921 | 97.8% |
| 2 | `ACK+FIN+PSH` | 45 | 1.1% |
| 3 | `ACK+PSH` | 30 | 0.7% |
| 4 | `SYN+ECE+CWR` | 9 | 0.2% |
| 5 | `ACK+FIN` | 3 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4366 | 99.9% |
| 2 | `wlan0` | 3 | 0.1% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `69.222.187.248` -> `7680` | 13 | 0.3% |
| 2 | `104.238.221.48` -> `22` | 11 | 0.3% |
| 3 | `52.88.236.22` -> `44958` | 10 | 0.2% |
| 4 | `159.65.233.253` -> `23` | 9 | 0.2% |
| 5 | `135.135.164.24` -> `7680` | 8 | 0.2% |
| 6 | `54.203.116.214` -> `47437` | 8 | 0.2% |
| 7 | `45.198.224.125` -> `8081` | 6 | 0.1% |
| 8 | `76.126.47.150` -> `7680` | 6 | 0.1% |
| 9 | `103.174.238.5` -> `5038` | 6 | 0.1% |
| 10 | `151.101.216.159` -> `53374` | 6 | 0.1% |
| 11 | `45.198.224.125` -> `9090` | 5 | 0.1% |
| 12 | `179.61.154.114` -> `22` | 5 | 0.1% |
| 13 | `85.187.219.8` -> `5060` | 5 | 0.1% |
| 14 | `85.234.131.81` -> `23` | 5 | 0.1% |
| 15 | `149.154.167.99` -> `43280` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-22 04:00:00:00 | 134 | 3.1% |
| 2026-12-22 05:00:00:00 | 179 | 4.1% |
| 2026-12-22 06:00:00:00 | 181 | 4.1% |
| 2026-12-22 07:00:00:00 | 181 | 4.1% |
| 2026-12-22 08:00:00:00 | 179 | 4.1% |
| 2026-12-22 09:00:00:00 | 181 | 4.1% |
| 2026-12-22 10:00:00:00 | 180 | 4.1% |
| 2026-12-22 11:00:00:00 | 185 | 4.2% |
| 2026-12-22 12:00:00:00 | 185 | 4.2% |
| 2026-12-22 13:00:00:00 | 179 | 4.1% |
| 2026-12-22 14:00:00:00 | 182 | 4.2% |
| 2026-12-22 15:00:00:00 | 194 | 4.4% |
| 2026-12-22 16:00:00:00 | 191 | 4.4% |
| 2026-12-22 17:00:00:00 | 193 | 4.4% |
| 2026-12-22 18:00:00:00 | 179 | 4.1% |
| 2026-12-22 19:00:00:00 | 180 | 4.1% |
| 2026-12-22 20:00:00:00 | 179 | 4.1% |
| 2026-12-22 21:00:00:00 | 181 | 4.1% |
| 2026-12-22 22:00:00:00 | 181 | 4.1% |
| 2026-12-22 23:00:00:00 | 180 | 4.1% |
| 2026-12-23 00:00:00:00 | 180 | 4.1% |
| 2026-12-23 01:00:00:00 | 179 | 4.1% |
| 2026-12-23 02:00:00:00 | 181 | 4.1% |
| 2026-12-23 03:00:00:00 | 179 | 4.1% |
| 2026-12-23 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Berngau, Germany | 196 | 49.5% |
| 2 | Ann Arbor, United States | 63 | 15.9% |
| 3 | Frankfurt am Main, Germany | 41 | 10.4% |
| 4 | Gravelines, France | 23 | 5.8% |
| 5 | Hillsboro, United States | 22 | 5.6% |
| 6 | Stockholm, Sweden | 15 | 3.8% |
| 7 | Fremont, United States | 13 | 3.3% |
| 8 | Dublin, United States | 12 | 3.0% |
| 9 | Warrenton, United States | 11 | 2.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `194.180.48.122` | 196 | 49.5% | Germany / Bavaria / Berngau / HostSlick | No apparent signal |
| 2 | `152.234.232.242` | 41 | 10.4% | Germany / Hesse / Frankfurt am Main / Xorek.Cloud Frankfurt | No apparent signal |
| 3 | `45.198.224.125` | 15 | 3.8% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 4 | `66.132.224.40` | 15 | 3.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 5 | `66.132.224.46` | 13 | 3.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 6 | `69.222.187.248` | 13 | 3.3% | United States / California / Fremont / AT&T Corp | No apparent signal |
| 7 | `3.131.24.55` | 12 | 3.0% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 8 | `85.217.140.30` | 12 | 3.0% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 9 | `66.132.224.43` | 12 | 3.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `66.132.224.38` | 12 | 3.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 11 | `91.230.168.142` | 11 | 2.8% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 12 | `91.230.168.129` | 11 | 2.8% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 13 | `66.132.224.44` | 11 | 2.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 14 | `91.231.89.205` | 11 | 2.8% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 15 | `195.184.76.89` | 11 | 2.8% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `3.131.24.55` | 12 | 100.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
