# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4322
- Unique source IPs: 2147
- Unique countries/cities (24h): 262
- Unique destination ports: 2885

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 71 | 1.6% |
| 2 | `22` | 50 | 1.2% |
| 3 | `8080` | 37 | 0.9% |
| 4 | `1433` | 31 | 0.7% |
| 5 | `5060` | 28 | 0.6% |
| 6 | `53` | 24 | 0.6% |
| 7 | `3389` | 23 | 0.5% |
| 8 | `8443` | 21 | 0.5% |
| 9 | `3306` | 19 | 0.4% |
| 10 | `8081` | 18 | 0.4% |
| 11 | `161` | 17 | 0.4% |
| 12 | `5432` | 16 | 0.4% |
| 13 | `2222` | 15 | 0.3% |
| 14 | `8888` | 14 | 0.3% |
| 15 | `465` | 13 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3974 | 91.9% |
| 2 | `UDP` | 339 | 7.8% |
| 3 | `47` | 6 | 0.1% |
| 4 | `132` | 3 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `45.129.199.58` | 871 | 20.2% |
| 2 | `162.35.33.22` | 56 | 1.3% |
| 3 | `66.132.224.38` | 14 | 0.3% |
| 4 | `18.217.208.51` | 13 | 0.3% |
| 5 | `185.65.135.179` | 13 | 0.3% |
| 6 | `66.132.224.36` | 13 | 0.3% |
| 7 | `66.132.224.35` | 11 | 0.3% |
| 8 | `86.54.31.36` | 11 | 0.3% |
| 9 | `66.132.224.34` | 10 | 0.2% |
| 10 | `66.132.224.43` | 10 | 0.2% |
| 11 | `45.198.224.125` | 9 | 0.2% |
| 12 | `91.230.168.129` | 9 | 0.2% |
| 13 | `195.184.76.180` | 9 | 0.2% |
| 14 | `18.190.15.50` | 9 | 0.2% |
| 15 | `91.230.168.190` | 9 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3957 | 99.6% |
| 2 | `ACK+PSH` | 9 | 0.2% |
| 3 | `SYN+ECE+CWR` | 6 | 0.2% |
| 4 | `ACK+FIN+PSH` | 2 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4322 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `103.174.238.5` -> `5038` | 6 | 0.1% |
| 2 | `159.65.233.253` -> `23` | 5 | 0.1% |
| 3 | `35.206.135.88` -> `995` | 5 | 0.1% |
| 4 | `104.238.118.239` -> `23` | 5 | 0.1% |
| 5 | `35.210.108.150` -> `15021` | 4 | 0.1% |
| 6 | `45.198.224.125` -> `8081` | 4 | 0.1% |
| 7 | `160.191.46.253` -> `22` | 4 | 0.1% |
| 8 | `142.251.0.188` -> `36298` | 4 | 0.1% |
| 9 | `178.20.210.152` -> `1723` | 4 | 0.1% |
| 10 | `93.123.109.6` -> `1723` | 4 | 0.1% |
| 11 | `117.27.135.82` -> `8888` | 3 | 0.1% |
| 12 | `62.84.182.25` -> `2332` | 3 | 0.1% |
| 13 | `45.198.224.125` -> `9090` | 3 | 0.1% |
| 14 | `206.189.156.72` -> `443` | 3 | 0.1% |
| 15 | `35.210.40.228` -> `8268` | 3 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-15 04:00:00:00 | 135 | 3.1% |
| 2026-12-15 05:00:00:00 | 178 | 4.1% |
| 2026-12-15 06:00:00:00 | 182 | 4.2% |
| 2026-12-15 07:00:00:00 | 180 | 4.2% |
| 2026-12-15 08:00:00:00 | 180 | 4.2% |
| 2026-12-15 09:00:00:00 | 181 | 4.2% |
| 2026-12-15 10:00:00:00 | 181 | 4.2% |
| 2026-12-15 11:00:00:00 | 180 | 4.2% |
| 2026-12-15 12:00:00:00 | 178 | 4.1% |
| 2026-12-15 13:00:00:00 | 182 | 4.2% |
| 2026-12-15 14:00:00:00 | 180 | 4.2% |
| 2026-12-15 15:00:00:00 | 180 | 4.2% |
| 2026-12-15 16:00:00:00 | 180 | 4.2% |
| 2026-12-15 17:00:00:00 | 180 | 4.2% |
| 2026-12-15 18:00:00:00 | 180 | 4.2% |
| 2026-12-15 19:00:00:00 | 180 | 4.2% |
| 2026-12-15 20:00:00:00 | 180 | 4.2% |
| 2026-12-15 21:00:00:00 | 180 | 4.2% |
| 2026-12-15 22:00:00:00 | 180 | 4.2% |
| 2026-12-15 23:00:00:00 | 180 | 4.2% |
| 2026-12-16 00:00:00:00 | 180 | 4.2% |
| 2026-12-16 01:00:00:00 | 179 | 4.1% |
| 2026-12-16 02:00:00:00 | 181 | 4.2% |
| 2026-12-16 03:00:00:00 | 180 | 4.2% |
| 2026-12-16 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Tallinn, Estonia | 871 | 81.6% |
| 2 | Ann Arbor, United States | 58 | 5.4% |
| 3 | Secaucus, United States | 56 | 5.2% |
| 4 | Dublin, United States | 22 | 2.1% |
| 5 | Stockholm, Sweden | 22 | 2.1% |
| 6 | Hillsboro, United States | 18 | 1.7% |
| 7 | Amsterdam, The Netherlands | 11 | 1.0% |
| 8 | Warrenton, United States | 9 | 0.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `45.129.199.58` | 871 | 81.6% | Estonia / Harjumaa / Tallinn / BlueVPS OU | No apparent signal |
| 2 | `162.35.33.22` | 56 | 5.2% | United States / New Jersey / Secaucus / Interserver, Inc | No apparent signal |
| 3 | `66.132.224.38` | 14 | 1.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 4 | `18.217.208.51` | 13 | 1.2% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 5 | `185.65.135.179` | 13 | 1.2% | Sweden / Stockholm County / Stockholm / 31173 Services AB | No apparent signal |
| 6 | `66.132.224.36` | 13 | 1.2% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 7 | `66.132.224.35` | 11 | 1.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 8 | `86.54.31.36` | 11 | 1.0% | The Netherlands / North Holland / Amsterdam / ADSL: Circle IT Solutions Limited | No apparent signal |
| 9 | `66.132.224.34` | 10 | 0.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `66.132.224.43` | 10 | 0.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 11 | `45.198.224.125` | 9 | 0.8% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 12 | `91.230.168.129` | 9 | 0.8% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 13 | `195.184.76.180` | 9 | 0.8% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 14 | `18.190.15.50` | 9 | 0.8% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `91.230.168.190` | 9 | 0.8% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `18.217.208.51` | 13 | 59.1% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 2 | `18.190.15.50` | 9 | 40.9% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
