# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4347
- Unique source IPs: 2547
- Unique countries/cities (24h): 283
- Unique destination ports: 2425

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 87 | 2.0% |
| 2 | `1433` | 51 | 1.2% |
| 3 | `22` | 47 | 1.1% |
| 4 | `5060` | 39 | 0.9% |
| 5 | `3389` | 37 | 0.9% |
| 6 | `8443` | 31 | 0.7% |
| 7 | `8080` | 30 | 0.7% |
| 8 | `53` | 27 | 0.6% |
| 9 | `8000` | 25 | 0.6% |
| 10 | `8888` | 21 | 0.5% |
| 11 | `3306` | 19 | 0.4% |
| 12 | `8081` | 19 | 0.4% |
| 13 | `1900` | 17 | 0.4% |
| 14 | `161` | 17 | 0.4% |
| 15 | `9200` | 17 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3941 | 90.7% |
| 2 | `UDP` | 393 | 9.0% |
| 3 | `47` | 10 | 0.2% |
| 4 | `132` | 3 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `66.132.224.41` | 15 | 0.3% |
| 2 | `66.132.224.39` | 14 | 0.3% |
| 3 | `66.132.224.36` | 14 | 0.3% |
| 4 | `66.132.224.46` | 14 | 0.3% |
| 5 | `66.132.224.31` | 13 | 0.3% |
| 6 | `66.132.224.42` | 13 | 0.3% |
| 7 | `100.50.17.159` | 13 | 0.3% |
| 8 | `66.132.224.34` | 12 | 0.3% |
| 9 | `195.184.76.198` | 12 | 0.3% |
| 10 | `66.132.224.33` | 12 | 0.3% |
| 11 | `3.131.24.55` | 12 | 0.3% |
| 12 | `91.230.168.190` | 12 | 0.3% |
| 13 | `91.230.168.211` | 11 | 0.3% |
| 14 | `150.129.10.54` | 11 | 0.3% |
| 15 | `151.243.11.230` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3881 | 98.5% |
| 2 | `ACK+FIN+PSH` | 25 | 0.6% |
| 3 | `ACK+PSH` | 16 | 0.4% |
| 4 | `SYN+ECE+CWR` | 15 | 0.4% |
| 5 | `ACK+FIN` | 4 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4347 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `103.174.238.5` -> `5038` | 9 | 0.2% |
| 2 | `93.123.109.6` -> `1723` | 6 | 0.1% |
| 3 | `200.138.46.120` -> `29900` | 6 | 0.1% |
| 4 | `159.65.233.253` -> `23` | 5 | 0.1% |
| 5 | `186.123.1.125` -> `1433` | 5 | 0.1% |
| 6 | `5.187.38.30` -> `34567` | 5 | 0.1% |
| 7 | `216.180.246.39` -> `53` | 5 | 0.1% |
| 8 | `104.238.118.239` -> `23` | 5 | 0.1% |
| 9 | `170.238.172.116` -> `3389` | 4 | 0.1% |
| 10 | `45.135.193.193` -> `8080` | 4 | 0.1% |
| 11 | `178.20.210.152` -> `1723` | 4 | 0.1% |
| 12 | `57.144.207.32` -> `62495` | 4 | 0.1% |
| 13 | `66.132.195.231` -> `2000` | 4 | 0.1% |
| 14 | `186.182.30.100` -> `56713` | 4 | 0.1% |
| 15 | `8.8.8.8` -> `49354` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-16 04:00:00:00 | 134 | 3.1% |
| 2026-12-16 05:00:00:00 | 180 | 4.1% |
| 2026-12-16 06:00:00:00 | 180 | 4.1% |
| 2026-12-16 07:00:00:00 | 179 | 4.1% |
| 2026-12-16 08:00:00:00 | 181 | 4.2% |
| 2026-12-16 09:00:00:00 | 178 | 4.1% |
| 2026-12-16 10:00:00:00 | 196 | 4.5% |
| 2026-12-16 11:00:00:00 | 184 | 4.2% |
| 2026-12-16 12:00:00:00 | 180 | 4.1% |
| 2026-12-16 13:00:00:00 | 180 | 4.1% |
| 2026-12-16 14:00:00:00 | 179 | 4.1% |
| 2026-12-16 15:00:00:00 | 178 | 4.1% |
| 2026-12-16 16:00:00:00 | 182 | 4.2% |
| 2026-12-16 17:00:00:00 | 179 | 4.1% |
| 2026-12-16 18:00:00:00 | 181 | 4.2% |
| 2026-12-16 19:00:00:00 | 180 | 4.1% |
| 2026-12-16 20:00:00:00 | 180 | 4.1% |
| 2026-12-16 21:00:00:00 | 180 | 4.1% |
| 2026-12-16 22:00:00:00 | 180 | 4.1% |
| 2026-12-16 23:00:00:00 | 180 | 4.1% |
| 2026-12-17 00:00:00:00 | 181 | 4.2% |
| 2026-12-17 01:00:00:00 | 187 | 4.3% |
| 2026-12-17 02:00:00:00 | 180 | 4.1% |
| 2026-12-17 03:00:00:00 | 182 | 4.2% |
| 2026-12-17 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Ann Arbor, United States | 107 | 56.6% |
| 2 | Hillsboro, United States | 23 | 12.2% |
| 3 | Ashburn, United States | 13 | 6.9% |
| 4 | Warrenton, United States | 12 | 6.3% |
| 5 | Dublin, United States | 12 | 6.3% |
| 6 | Dronten, The Netherlands | 11 | 5.8% |
| 7 | Frankfurt am Main, Germany | 11 | 5.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `66.132.224.41` | 15 | 7.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 2 | `66.132.224.39` | 14 | 7.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 3 | `66.132.224.36` | 14 | 7.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 4 | `66.132.224.46` | 14 | 7.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 5 | `66.132.224.31` | 13 | 6.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 6 | `66.132.224.42` | 13 | 6.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 7 | `100.50.17.159` | 13 | 6.9% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 8 | `66.132.224.34` | 12 | 6.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 9 | `195.184.76.198` | 12 | 6.3% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 10 | `66.132.224.33` | 12 | 6.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 11 | `3.131.24.55` | 12 | 6.3% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 12 | `91.230.168.190` | 12 | 6.3% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 13 | `91.230.168.211` | 11 | 5.8% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 14 | `150.129.10.54` | 11 | 5.8% | The Netherlands / Flevoland / Dronten / TIG | No apparent signal |
| 15 | `151.243.11.230` | 11 | 5.8% | Germany / Hesse / Frankfurt am Main / Private Customer | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `100.50.17.159` | 13 | 52.0% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 2 | `3.131.24.55` | 12 | 48.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
