# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4320
- Unique source IPs: 2314
- Unique countries/cities (24h): 261
- Unique destination ports: 2498

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 83 | 1.9% |
| 2 | `22` | 83 | 1.9% |
| 3 | `1433` | 35 | 0.8% |
| 4 | `5060` | 33 | 0.8% |
| 5 | `8080` | 32 | 0.7% |
| 6 | `3389` | 29 | 0.7% |
| 7 | `53` | 28 | 0.6% |
| 8 | `8000` | 26 | 0.6% |
| 9 | `8443` | 24 | 0.6% |
| 10 | `3306` | 21 | 0.5% |
| 11 | `9200` | 18 | 0.4% |
| 12 | `2222` | 17 | 0.4% |
| 13 | `1723` | 17 | 0.4% |
| 14 | `8081` | 15 | 0.3% |
| 15 | `21` | 14 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3972 | 91.9% |
| 2 | `UDP` | 341 | 7.9% |
| 3 | `47` | 6 | 0.1% |
| 4 | `132` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `193.32.162.205` | 454 | 10.5% |
| 2 | `167.94.146.43` | 25 | 0.6% |
| 3 | `204.76.203.231` | 23 | 0.5% |
| 4 | `149.245.196.34` | 22 | 0.5% |
| 5 | `45.198.224.125` | 16 | 0.4% |
| 6 | `66.132.224.37` | 14 | 0.3% |
| 7 | `100.50.17.159` | 13 | 0.3% |
| 8 | `18.221.179.104` | 12 | 0.3% |
| 9 | `66.132.224.43` | 12 | 0.3% |
| 10 | `91.230.168.142` | 12 | 0.3% |
| 11 | `66.132.224.32` | 12 | 0.3% |
| 12 | `91.196.152.206` | 11 | 0.3% |
| 13 | `18.217.208.51` | 11 | 0.3% |
| 14 | `66.132.224.36` | 11 | 0.3% |
| 15 | `44.215.219.236` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3955 | 99.6% |
| 2 | `ACK+PSH` | 11 | 0.3% |
| 3 | `SYN+ECE+CWR` | 5 | 0.1% |
| 4 | `ACK` | 1 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4320 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `218.90.15.230` -> `23` | 7 | 0.2% |
| 2 | `85.234.131.81` -> `23` | 5 | 0.1% |
| 3 | `186.123.1.125` -> `1433` | 5 | 0.1% |
| 4 | `103.212.121.191` -> `22` | 5 | 0.1% |
| 5 | `167.94.146.55` -> `8443` | 5 | 0.1% |
| 6 | `147.93.176.170` -> `5060` | 4 | 0.1% |
| 7 | `45.198.224.125` -> `8081` | 4 | 0.1% |
| 8 | `141.98.10.76` -> `34567` | 4 | 0.1% |
| 9 | `178.20.210.151` -> `22` | 4 | 0.1% |
| 10 | `45.198.224.125` -> `9090` | 4 | 0.1% |
| 11 | `35.210.93.97` -> `8080` | 4 | 0.1% |
| 12 | `45.198.224.125` -> `2087` | 4 | 0.1% |
| 13 | `45.198.224.125` -> `8080` | 4 | 0.1% |
| 14 | `165.101.231.130` -> `5038` | 4 | 0.1% |
| 15 | `93.123.109.6` -> `1723` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-11 04:00:00:00 | 134 | 3.1% |
| 2026-12-11 05:00:00:00 | 180 | 4.2% |
| 2026-12-11 06:00:00:00 | 180 | 4.2% |
| 2026-12-11 07:00:00:00 | 180 | 4.2% |
| 2026-12-11 08:00:00:00 | 179 | 4.1% |
| 2026-12-11 09:00:00:00 | 177 | 4.1% |
| 2026-12-11 10:00:00:00 | 184 | 4.3% |
| 2026-12-11 11:00:00:00 | 180 | 4.2% |
| 2026-12-11 12:00:00:00 | 180 | 4.2% |
| 2026-12-11 13:00:00:00 | 180 | 4.2% |
| 2026-12-11 14:00:00:00 | 180 | 4.2% |
| 2026-12-11 15:00:00:00 | 180 | 4.2% |
| 2026-12-11 16:00:00:00 | 180 | 4.2% |
| 2026-12-11 17:00:00:00 | 179 | 4.1% |
| 2026-12-11 18:00:00:00 | 180 | 4.2% |
| 2026-12-11 19:00:00:00 | 181 | 4.2% |
| 2026-12-11 20:00:00:00 | 179 | 4.1% |
| 2026-12-11 21:00:00:00 | 181 | 4.2% |
| 2026-12-11 22:00:00:00 | 180 | 4.2% |
| 2026-12-11 23:00:00:00 | 177 | 4.1% |
| 2026-12-12 00:00:00:00 | 183 | 4.2% |
| 2026-12-12 01:00:00:00 | 180 | 4.2% |
| 2026-12-12 02:00:00:00 | 180 | 4.2% |
| 2026-12-12 03:00:00:00 | 180 | 4.2% |
| 2026-12-12 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Amsterdam, The Netherlands | 476 | 72.2% |
| 2 | Ann Arbor, United States | 49 | 7.4% |
| 3 | Frankfurt am Main, Germany | 25 | 3.8% |
| 4 | Ashburn, United States | 24 | 3.6% |
| 5 | Eygelshoven, The Netherlands | 23 | 3.5% |
| 6 | Dublin, United States | 23 | 3.5% |
| 7 | Stockholm, Sweden | 16 | 2.4% |
| 8 | Hillsboro, United States | 12 | 1.8% |
| 9 | Roubaix, France | 11 | 1.7% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `193.32.162.205` | 454 | 68.9% | The Netherlands / North Holland / Amsterdam / Techoff SRV Limited | No apparent signal |
| 2 | `167.94.146.43` | 25 | 3.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 3 | `204.76.203.231` | 23 | 3.5% | The Netherlands / Limburg / Eygelshoven / Intelligence Hosting LLC | No apparent signal |
| 4 | `149.245.196.34` | 22 | 3.3% | The Netherlands / North Holland / Amsterdam / Nimbus IP Networks BV | No apparent signal |
| 5 | `45.198.224.125` | 16 | 2.4% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 6 | `66.132.224.37` | 14 | 2.1% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 7 | `100.50.17.159` | 13 | 2.0% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 8 | `18.221.179.104` | 12 | 1.8% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 9 | `66.132.224.43` | 12 | 1.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `91.230.168.142` | 12 | 1.8% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 11 | `66.132.224.32` | 12 | 1.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 12 | `91.196.152.206` | 11 | 1.7% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 13 | `18.217.208.51` | 11 | 1.7% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 14 | `66.132.224.36` | 11 | 1.7% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 15 | `44.215.219.236` | 11 | 1.7% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `100.50.17.159` | 13 | 27.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 2 | `18.221.179.104` | 12 | 25.5% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 3 | `18.217.208.51` | 11 | 23.4% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 4 | `44.215.219.236` | 11 | 23.4% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
