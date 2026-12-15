# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4320
- Unique source IPs: 2553
- Unique countries/cities (24h): 276
- Unique destination ports: 2458

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 80 | 1.9% |
| 2 | `22` | 69 | 1.6% |
| 3 | `1433` | 47 | 1.1% |
| 4 | `8080` | 39 | 0.9% |
| 5 | `53` | 30 | 0.7% |
| 6 | `5060` | 28 | 0.6% |
| 7 | `3389` | 26 | 0.6% |
| 8 | `unknown` | 23 | 0.5% |
| 9 | `8443` | 21 | 0.5% |
| 10 | `3306` | 20 | 0.5% |
| 11 | `161` | 20 | 0.5% |
| 12 | `8000` | 19 | 0.4% |
| 13 | `9200` | 19 | 0.4% |
| 14 | `2222` | 19 | 0.4% |
| 15 | `1723` | 19 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3932 | 91.0% |
| 2 | `UDP` | 365 | 8.4% |
| 3 | `47` | 11 | 0.3% |
| 4 | `132` | 6 | 0.1% |
| 5 | `2` | 5 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `100.49.117.77` | 16 | 0.4% |
| 2 | `66.132.224.33` | 16 | 0.4% |
| 3 | `66.132.224.36` | 15 | 0.3% |
| 4 | `66.132.224.34` | 15 | 0.3% |
| 5 | `66.132.224.42` | 14 | 0.3% |
| 6 | `18.190.15.50` | 13 | 0.3% |
| 7 | `195.184.76.71` | 13 | 0.3% |
| 8 | `86.54.31.36` | 13 | 0.3% |
| 9 | `66.132.224.45` | 13 | 0.3% |
| 10 | `195.184.76.62` | 13 | 0.3% |
| 11 | `45.198.224.125` | 13 | 0.3% |
| 12 | `91.230.168.190` | 13 | 0.3% |
| 13 | `66.132.224.38` | 12 | 0.3% |
| 14 | `3.83.245.221` | 12 | 0.3% |
| 15 | `100.50.17.159` | 12 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3916 | 99.6% |
| 2 | `SYN+ECE+CWR` | 9 | 0.2% |
| 3 | `ACK+PSH` | 7 | 0.2% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4315 | 99.9% |
| 2 | `wlan0` | 5 | 0.1% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `69.5.169.33` -> `29900` | 7 | 0.2% |
| 2 | `104.238.118.239` -> `23` | 5 | 0.1% |
| 3 | `178.20.210.152` -> `1723` | 5 | 0.1% |
| 4 | `45.198.224.125` -> `9090` | 5 | 0.1% |
| 5 | `45.198.224.251` -> `53` | 5 | 0.1% |
| 6 | `160.119.76.206` -> `5060` | 5 | 0.1% |
| 7 | `192.168.100.193` -> `unknown` | 5 | 0.1% |
| 8 | `202.46.28.142` -> `2222` | 4 | 0.1% |
| 9 | `45.135.193.193` -> `8080` | 4 | 0.1% |
| 10 | `93.123.109.6` -> `1723` | 4 | 0.1% |
| 11 | `8.210.85.238` -> `2222` | 4 | 0.1% |
| 12 | `62.210.142.39` -> `8080` | 4 | 0.1% |
| 13 | `185.224.128.16` -> `4145` | 3 | 0.1% |
| 14 | `35.210.237.229` -> `63256` | 3 | 0.1% |
| 15 | `45.198.224.125` -> `8080` | 3 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-14 04:00:00:00 | 134 | 3.1% |
| 2026-12-14 05:00:00:00 | 180 | 4.2% |
| 2026-12-14 06:00:00:00 | 178 | 4.1% |
| 2026-12-14 07:00:00:00 | 181 | 4.2% |
| 2026-12-14 08:00:00:00 | 181 | 4.2% |
| 2026-12-14 09:00:00:00 | 178 | 4.1% |
| 2026-12-14 10:00:00:00 | 182 | 4.2% |
| 2026-12-14 11:00:00:00 | 180 | 4.2% |
| 2026-12-14 12:00:00:00 | 179 | 4.1% |
| 2026-12-14 13:00:00:00 | 179 | 4.1% |
| 2026-12-14 14:00:00:00 | 181 | 4.2% |
| 2026-12-14 15:00:00:00 | 180 | 4.2% |
| 2026-12-14 16:00:00:00 | 179 | 4.1% |
| 2026-12-14 17:00:00:00 | 182 | 4.2% |
| 2026-12-14 18:00:00:00 | 177 | 4.1% |
| 2026-12-14 19:00:00:00 | 183 | 4.2% |
| 2026-12-14 20:00:00:00 | 179 | 4.1% |
| 2026-12-14 21:00:00:00 | 180 | 4.2% |
| 2026-12-14 22:00:00:00 | 179 | 4.1% |
| 2026-12-14 23:00:00:00 | 182 | 4.2% |
| 2026-12-15 00:00:00:00 | 178 | 4.1% |
| 2026-12-15 01:00:00:00 | 181 | 4.2% |
| 2026-12-15 02:00:00:00 | 180 | 4.2% |
| 2026-12-15 03:00:00:00 | 180 | 4.2% |
| 2026-12-15 04:00:00:00 | 47 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Ann Arbor, United States | 85 | 41.9% |
| 2 | Ashburn, United States | 40 | 19.7% |
| 3 | Warrenton, United States | 26 | 12.8% |
| 4 | Dublin, United States | 13 | 6.4% |
| 5 | Amsterdam, The Netherlands | 13 | 6.4% |
| 6 | Stockholm, Sweden | 13 | 6.4% |
| 7 | Hillsboro, United States | 13 | 6.4% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `100.49.117.77` | 16 | 7.9% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 2 | `66.132.224.33` | 16 | 7.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 3 | `66.132.224.36` | 15 | 7.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 4 | `66.132.224.34` | 15 | 7.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 5 | `66.132.224.42` | 14 | 6.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 6 | `18.190.15.50` | 13 | 6.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 7 | `195.184.76.71` | 13 | 6.4% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 8 | `86.54.31.36` | 13 | 6.4% | The Netherlands / North Holland / Amsterdam / ADSL: Circle IT Solutions Limited | No apparent signal |
| 9 | `66.132.224.45` | 13 | 6.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `195.184.76.62` | 13 | 6.4% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 11 | `45.198.224.125` | 13 | 6.4% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 12 | `91.230.168.190` | 13 | 6.4% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 13 | `66.132.224.38` | 12 | 5.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 14 | `3.83.245.221` | 12 | 5.9% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 15 | `100.50.17.159` | 12 | 5.9% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `100.49.117.77` | 16 | 30.2% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 2 | `18.190.15.50` | 13 | 24.5% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 3 | `3.83.245.221` | 12 | 22.6% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `100.50.17.159` | 12 | 22.6% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
