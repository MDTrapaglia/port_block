# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4330
- Unique source IPs: 2594
- Unique countries/cities (24h): 361
- Unique destination ports: 2354

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 363 | 8.4% |
| 2 | `22` | 66 | 1.5% |
| 3 | `3389` | 42 | 1.0% |
| 4 | `53` | 42 | 1.0% |
| 5 | `5060` | 39 | 0.9% |
| 6 | `8080` | 32 | 0.7% |
| 7 | `1433` | 25 | 0.6% |
| 8 | `3306` | 24 | 0.6% |
| 9 | `8000` | 23 | 0.5% |
| 10 | `8081` | 23 | 0.5% |
| 11 | `8443` | 19 | 0.4% |
| 12 | `8088` | 18 | 0.4% |
| 13 | `2222` | 18 | 0.4% |
| 14 | `8888` | 16 | 0.4% |
| 15 | `21` | 15 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3939 | 91.0% |
| 2 | `UDP` | 385 | 8.9% |
| 3 | `47` | 4 | 0.1% |
| 4 | `132` | 2 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `167.94.146.41` | 20 | 0.5% |
| 2 | `204.76.203.231` | 17 | 0.4% |
| 3 | `167.94.146.40` | 16 | 0.4% |
| 4 | `167.94.146.39` | 15 | 0.3% |
| 5 | `167.94.146.34` | 15 | 0.3% |
| 6 | `167.94.146.45` | 14 | 0.3% |
| 7 | `167.94.146.47` | 14 | 0.3% |
| 8 | `186.179.103.146` | 14 | 0.3% |
| 9 | `45.198.224.125` | 13 | 0.3% |
| 10 | `35.169.206.177` | 13 | 0.3% |
| 11 | `221.229.101.250` | 13 | 0.3% |
| 12 | `167.94.146.32` | 13 | 0.3% |
| 13 | `167.94.146.38` | 13 | 0.3% |
| 14 | `2.22.149.144` | 12 | 0.3% |
| 15 | `216.180.246.132` | 12 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3916 | 99.4% |
| 2 | `ACK+FIN+PSH` | 11 | 0.3% |
| 3 | `ACK+PSH` | 8 | 0.2% |
| 4 | `SYN+ECE+CWR` | 3 | 0.1% |
| 5 | `ACK+FIN` | 1 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4330 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `186.179.103.146` -> `23` | 14 | 0.3% |
| 2 | `221.229.101.250` -> `23` | 13 | 0.3% |
| 3 | `69.17.52.1` -> `8333` | 8 | 0.2% |
| 4 | `45.198.224.125` -> `2087` | 6 | 0.1% |
| 5 | `69.5.169.17` -> `29900` | 6 | 0.1% |
| 6 | `216.180.246.132` -> `2085` | 6 | 0.1% |
| 7 | `216.180.246.132` -> `2088` | 6 | 0.1% |
| 8 | `45.198.224.251` -> `53` | 5 | 0.1% |
| 9 | `151.243.11.230` -> `53` | 5 | 0.1% |
| 10 | `93.123.109.6` -> `1723` | 5 | 0.1% |
| 11 | `8.137.164.169` -> `2222` | 5 | 0.1% |
| 12 | `35.210.208.25` -> `465` | 4 | 0.1% |
| 13 | `195.211.191.112` -> `623` | 4 | 0.1% |
| 14 | `104.238.118.239` -> `23` | 4 | 0.1% |
| 15 | `45.198.224.125` -> `9090` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-08 04:00:00:00 | 134 | 3.1% |
| 2026-12-08 05:00:00:00 | 179 | 4.1% |
| 2026-12-08 06:00:00:00 | 181 | 4.2% |
| 2026-12-08 07:00:00:00 | 180 | 4.2% |
| 2026-12-08 08:00:00:00 | 180 | 4.2% |
| 2026-12-08 09:00:00:00 | 180 | 4.2% |
| 2026-12-08 10:00:00:00 | 180 | 4.2% |
| 2026-12-08 11:00:00:00 | 178 | 4.1% |
| 2026-12-08 12:00:00:00 | 181 | 4.2% |
| 2026-12-08 13:00:00:00 | 181 | 4.2% |
| 2026-12-08 14:00:00:00 | 180 | 4.2% |
| 2026-12-08 15:00:00:00 | 179 | 4.1% |
| 2026-12-08 16:00:00:00 | 179 | 4.1% |
| 2026-12-08 17:00:00:00 | 182 | 4.2% |
| 2026-12-08 18:00:00:00 | 180 | 4.2% |
| 2026-12-08 19:00:00:00 | 179 | 4.1% |
| 2026-12-08 20:00:00:00 | 181 | 4.2% |
| 2026-12-08 21:00:00:00 | 180 | 4.2% |
| 2026-12-08 22:00:00:00 | 180 | 4.2% |
| 2026-12-08 23:00:00:00 | 178 | 4.1% |
| 2026-12-09 00:00:00:00 | 181 | 4.2% |
| 2026-12-09 01:00:00:00 | 192 | 4.4% |
| 2026-12-09 02:00:00:00 | 180 | 4.2% |
| 2026-12-09 03:00:00:00 | 181 | 4.2% |
| 2026-12-09 04:00:00:00 | 44 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Frankfurt am Main, Germany | 120 | 56.1% |
| 2 | Eygelshoven, The Netherlands | 17 | 7.9% |
| 3 | Puerto López, Colombia | 14 | 6.5% |
| 4 | Stockholm, Sweden | 13 | 6.1% |
| 5 | Ashburn, United States | 13 | 6.1% |
| 6 | Nanjing, China | 13 | 6.1% |
| 7 | Buenos Aires, Argentina | 12 | 5.6% |
| 8 | Massy, France | 12 | 5.6% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `167.94.146.41` | 20 | 9.3% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 2 | `204.76.203.231` | 17 | 7.9% | The Netherlands / Limburg / Eygelshoven / Intelligence Hosting LLC | No apparent signal |
| 3 | `167.94.146.40` | 16 | 7.5% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 4 | `167.94.146.39` | 15 | 7.0% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 5 | `167.94.146.34` | 15 | 7.0% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 6 | `167.94.146.45` | 14 | 6.5% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 7 | `167.94.146.47` | 14 | 6.5% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 8 | `186.179.103.146` | 14 | 6.5% | Colombia / Meta Department / Puerto López / UNIMOS | Hosting/Cloud (colo) |
| 9 | `45.198.224.125` | 13 | 6.1% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 10 | `35.169.206.177` | 13 | 6.1% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 11 | `221.229.101.250` | 13 | 6.1% | China / Jiangsu / Nanjing / Chinanet JS | No apparent signal |
| 12 | `167.94.146.32` | 13 | 6.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 13 | `167.94.146.38` | 13 | 6.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 14 | `2.22.149.144` | 12 | 5.6% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 15 | `216.180.246.132` | 12 | 5.6% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `186.179.103.146` | 14 | 27.5% | Hosting/Cloud (colo) | Colombia / Meta Department / Puerto López / UNIMOS |
| 2 | `35.169.206.177` | 13 | 25.5% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 3 | `2.22.149.144` | 12 | 23.5% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 4 | `216.180.246.132` | 12 | 23.5% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
