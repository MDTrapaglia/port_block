# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4377
- Unique source IPs: 2498
- Unique countries/cities (24h): 274
- Unique destination ports: 2506

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `7680` | 183 | 4.2% |
| 2 | `23` | 69 | 1.6% |
| 3 | `22` | 65 | 1.5% |
| 4 | `8080` | 48 | 1.1% |
| 5 | `1433` | 44 | 1.0% |
| 6 | `3389` | 32 | 0.7% |
| 7 | `53` | 26 | 0.6% |
| 8 | `8443` | 24 | 0.5% |
| 9 | `5060` | 24 | 0.5% |
| 10 | `8000` | 21 | 0.5% |
| 11 | `8081` | 20 | 0.5% |
| 12 | `5432` | 18 | 0.4% |
| 13 | `3306` | 18 | 0.4% |
| 14 | `9200` | 18 | 0.4% |
| 15 | `123` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4009 | 91.6% |
| 2 | `UDP` | 361 | 8.2% |
| 3 | `132` | 4 | 0.1% |
| 4 | `47` | 2 | 0.0% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `102.220.160.153` | 75 | 1.7% |
| 2 | `23.119.246.176` | 60 | 1.4% |
| 3 | `181.199.59.17` | 27 | 0.6% |
| 4 | `63.225.196.45` | 24 | 0.5% |
| 5 | `8.243.6.114` | 24 | 0.5% |
| 6 | `108.207.246.207` | 18 | 0.4% |
| 7 | `45.198.224.125` | 15 | 0.3% |
| 8 | `66.132.224.44` | 14 | 0.3% |
| 9 | `66.132.224.41` | 14 | 0.3% |
| 10 | `69.222.187.248` | 14 | 0.3% |
| 11 | `66.132.224.42` | 13 | 0.3% |
| 12 | `66.132.224.40` | 13 | 0.3% |
| 13 | `66.132.224.32` | 13 | 0.3% |
| 14 | `100.49.117.77` | 12 | 0.3% |
| 15 | `66.132.224.38` | 12 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3927 | 98.0% |
| 2 | `ACK+FIN+PSH` | 50 | 1.2% |
| 3 | `ACK+PSH` | 15 | 0.4% |
| 4 | `SYN+ECE+CWR` | 8 | 0.2% |
| 5 | `ACK+FIN` | 7 | 0.2% |
| 6 | `ACK` | 2 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4377 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23.119.246.176` -> `7680` | 60 | 1.4% |
| 2 | `181.199.59.17` -> `7680` | 27 | 0.6% |
| 3 | `63.225.196.45` -> `7680` | 24 | 0.5% |
| 4 | `8.243.6.114` -> `7680` | 24 | 0.5% |
| 5 | `108.207.246.207` -> `7680` | 18 | 0.4% |
| 6 | `69.222.187.248` -> `7680` | 14 | 0.3% |
| 7 | `135.135.164.24` -> `7680` | 8 | 0.2% |
| 8 | `103.174.238.5` -> `5038` | 7 | 0.2% |
| 9 | `85.234.131.81` -> `23` | 7 | 0.2% |
| 10 | `151.101.218.73` -> `53232` | 7 | 0.2% |
| 11 | `45.198.224.125` -> `8080` | 6 | 0.1% |
| 12 | `104.238.118.239` -> `23` | 6 | 0.1% |
| 13 | `159.65.233.253` -> `23` | 6 | 0.1% |
| 14 | `66.132.172.217` -> `53` | 6 | 0.1% |
| 15 | `178.20.210.152` -> `1723` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-21 04:00:00:00 | 133 | 3.0% |
| 2026-12-21 05:00:00:00 | 180 | 4.1% |
| 2026-12-21 06:00:00:00 | 181 | 4.1% |
| 2026-12-21 07:00:00:00 | 178 | 4.1% |
| 2026-12-21 08:00:00:00 | 181 | 4.1% |
| 2026-12-21 09:00:00:00 | 180 | 4.1% |
| 2026-12-21 10:00:00:00 | 180 | 4.1% |
| 2026-12-21 11:00:00:00 | 183 | 4.2% |
| 2026-12-21 12:00:00:00 | 181 | 4.1% |
| 2026-12-21 13:00:00:00 | 179 | 4.1% |
| 2026-12-21 14:00:00:00 | 180 | 4.1% |
| 2026-12-21 15:00:00:00 | 180 | 4.1% |
| 2026-12-21 16:00:00:00 | 179 | 4.1% |
| 2026-12-21 17:00:00:00 | 181 | 4.1% |
| 2026-12-21 18:00:00:00 | 191 | 4.4% |
| 2026-12-21 19:00:00:00 | 180 | 4.1% |
| 2026-12-21 20:00:00:00 | 177 | 4.0% |
| 2026-12-21 21:00:00:00 | 183 | 4.2% |
| 2026-12-21 22:00:00:00 | 199 | 4.5% |
| 2026-12-21 23:00:00:00 | 191 | 4.4% |
| 2026-12-22 00:00:00:00 | 177 | 4.0% |
| 2026-12-22 01:00:00:00 | 182 | 4.2% |
| 2026-12-22 02:00:00:00 | 194 | 4.4% |
| 2026-12-22 03:00:00:00 | 181 | 4.1% |
| 2026-12-22 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Ann Arbor, United States | 79 | 22.7% |
| 2 | Ljubljana, Slovenia | 75 | 21.6% |
| 3 | El Dorado Hills, United States | 60 | 17.2% |
| 4 | Quito, Ecuador | 27 | 7.8% |
| 5 | Phoenix, United States | 24 | 6.9% |
| 6 | Buenos Aires, Argentina | 24 | 6.9% |
| 7 | Austin, United States | 18 | 5.2% |
| 8 | Stockholm, Sweden | 15 | 4.3% |
| 9 | Fremont, United States | 14 | 4.0% |
| 10 | Ashburn, United States | 12 | 3.4% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `102.220.160.153` | 75 | 21.6% | Slovenia / Ljubljana / Ljubljana / Network | No apparent signal |
| 2 | `23.119.246.176` | 60 | 17.2% | United States / California / El Dorado Hills / AT&T Enterprises, LLC | No apparent signal |
| 3 | `181.199.59.17` | 27 | 7.8% | Ecuador / Pichincha / Quito / Ecuanet - Corporacion Ecuatoriana De Informacion | No apparent signal |
| 4 | `63.225.196.45` | 24 | 6.9% | United States / Arizona / Phoenix / CenturyLink, Inc | No apparent signal |
| 5 | `8.243.6.114` | 24 | 6.9% | Argentina / Buenos Aires F.D. / Buenos Aires / Building Networks S.A | No apparent signal |
| 6 | `108.207.246.207` | 18 | 5.2% | United States / Texas / Austin / AT&T Enterprises, LLC | No apparent signal |
| 7 | `45.198.224.125` | 15 | 4.3% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 8 | `66.132.224.44` | 14 | 4.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 9 | `66.132.224.41` | 14 | 4.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `69.222.187.248` | 14 | 4.0% | United States / California / Fremont / AT&T Corp | No apparent signal |
| 11 | `66.132.224.42` | 13 | 3.7% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 12 | `66.132.224.40` | 13 | 3.7% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 13 | `66.132.224.32` | 13 | 3.7% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 14 | `100.49.117.77` | 12 | 3.4% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 15 | `66.132.224.38` | 12 | 3.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `100.49.117.77` | 12 | 100.0% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
