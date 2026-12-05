# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4453
- Unique source IPs: 2483
- Unique countries/cities (24h): 339
- Unique destination ports: 2390

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 354 | 7.9% |
| 2 | `22` | 61 | 1.4% |
| 3 | `3389` | 39 | 0.9% |
| 4 | `5060` | 36 | 0.8% |
| 5 | `8080` | 33 | 0.7% |
| 6 | `53` | 31 | 0.7% |
| 7 | `7680` | 25 | 0.6% |
| 8 | `27017` | 21 | 0.5% |
| 9 | `8443` | 19 | 0.4% |
| 10 | `unknown` | 19 | 0.4% |
| 11 | `3000` | 18 | 0.4% |
| 12 | `8081` | 18 | 0.4% |
| 13 | `2222` | 16 | 0.4% |
| 14 | `161` | 16 | 0.4% |
| 15 | `1723` | 15 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4009 | 90.0% |
| 2 | `UDP` | 425 | 9.5% |
| 3 | `132` | 12 | 0.3% |
| 4 | `47` | 3 | 0.1% |
| 5 | `41` | 3 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.47` | 110 | 2.5% |
| 2 | `130.12.181.21` | 56 | 1.3% |
| 3 | `43.249.191.2` | 52 | 1.2% |
| 4 | `151.101.218.13` | 45 | 1.0% |
| 5 | `115.96.129.181` | 37 | 0.8% |
| 6 | `102.220.160.199` | 36 | 0.8% |
| 7 | `49.206.49.156` | 33 | 0.7% |
| 8 | `70.228.75.227` | 22 | 0.5% |
| 9 | `220.132.31.71` | 14 | 0.3% |
| 10 | `151.101.218.73` | 14 | 0.3% |
| 11 | `57.144.103.32` | 14 | 0.3% |
| 12 | `91.231.89.0` | 13 | 0.3% |
| 13 | `18.221.179.104` | 12 | 0.3% |
| 14 | `91.196.152.206` | 12 | 0.3% |
| 15 | `45.198.224.125` | 12 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3842 | 95.8% |
| 2 | `ACK+FIN+PSH` | 116 | 2.9% |
| 3 | `ACK+PSH` | 29 | 0.7% |
| 4 | `ACK+FIN` | 18 | 0.4% |
| 5 | `SYN+ECE+CWR` | 2 | 0.0% |
| 6 | `RST` | 2 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4453 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `115.96.129.181` -> `23` | 37 | 0.8% |
| 2 | `70.228.75.227` -> `7680` | 22 | 0.5% |
| 3 | `220.132.31.71` -> `23` | 14 | 0.3% |
| 4 | `85.234.131.81` -> `23` | 9 | 0.2% |
| 5 | `79.124.56.190` -> `unknown` | 8 | 0.2% |
| 6 | `216.180.246.47` -> `2088` | 8 | 0.2% |
| 7 | `2.23.164.171` -> `55424` | 7 | 0.2% |
| 8 | `216.180.246.47` -> `2078` | 7 | 0.2% |
| 9 | `216.180.246.47` -> `2082` | 7 | 0.2% |
| 10 | `93.123.109.6` -> `1723` | 6 | 0.1% |
| 11 | `2.23.164.37` -> `55879` | 6 | 0.1% |
| 12 | `216.180.246.47` -> `2077` | 6 | 0.1% |
| 13 | `216.180.246.47` -> `2080` | 6 | 0.1% |
| 14 | `151.101.218.13` -> `58474` | 6 | 0.1% |
| 15 | `154.58.4.13` -> `5060` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-04 04:00:00:00 | 132 | 3.0% |
| 2026-12-04 05:00:00:00 | 180 | 4.0% |
| 2026-12-04 06:00:00:00 | 181 | 4.1% |
| 2026-12-04 07:00:00:00 | 178 | 4.0% |
| 2026-12-04 08:00:00:00 | 201 | 4.5% |
| 2026-12-04 09:00:00:00 | 179 | 4.0% |
| 2026-12-04 10:00:00:00 | 180 | 4.0% |
| 2026-12-04 11:00:00:00 | 181 | 4.1% |
| 2026-12-04 12:00:00:00 | 186 | 4.2% |
| 2026-12-04 13:00:00:00 | 198 | 4.4% |
| 2026-12-04 14:00:00:00 | 180 | 4.0% |
| 2026-12-04 15:00:00:00 | 181 | 4.1% |
| 2026-12-04 16:00:00:00 | 186 | 4.2% |
| 2026-12-04 17:00:00:00 | 177 | 4.0% |
| 2026-12-04 18:00:00:00 | 184 | 4.1% |
| 2026-12-04 19:00:00:00 | 203 | 4.6% |
| 2026-12-04 20:00:00:00 | 181 | 4.1% |
| 2026-12-04 21:00:00:00 | 207 | 4.6% |
| 2026-12-04 22:00:00:00 | 186 | 4.2% |
| 2026-12-04 23:00:00:00 | 183 | 4.1% |
| 2026-12-05 00:00:00:00 | 181 | 4.1% |
| 2026-12-05 01:00:00:00 | 180 | 4.0% |
| 2026-12-05 02:00:00:00 | 179 | 4.0% |
| 2026-12-05 03:00:00:00 | 205 | 4.6% |
| 2026-12-05 04:00:00:00 | 44 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 110 | 22.8% |
| 2 | Ljubljana, Slovenia | 92 | 19.1% |
| 3 | Mumbai, India | 52 | 10.8% |
| 4 | Buenos Aires, Argentina | 45 | 9.3% |
| 5 | Kolkata, India | 37 | 7.7% |
| 6 | Hyderabad, India | 33 | 6.8% |
| 7 | Fremont, United States | 22 | 4.6% |
| 8 | Kaohsiung, Taiwan | 14 | 2.9% |
| 9 | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | 14 | 2.9% |
| 10 | El Talar, Argentina | 14 | 2.9% |
| 11 | Gravelines, France | 13 | 2.7% |
| 12 | Dublin, United States | 12 | 2.5% |
| 13 | Roubaix, France | 12 | 2.5% |
| 14 | Stockholm, Sweden | 12 | 2.5% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.47` | 110 | 22.8% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |
| 2 | `130.12.181.21` | 56 | 11.6% | Slovenia / Ljubljana / Ljubljana / Netiface LLC | No apparent signal |
| 3 | `43.249.191.2` | 52 | 10.8% | India / Maharashtra / Mumbai / Strad Solutions | No apparent signal |
| 4 | `151.101.218.13` | 45 | 9.3% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 5 | `115.96.129.181` | 37 | 7.7% | India / West Bengal / Kolkata / Hathway IP over Cable Internet Access | No apparent signal |
| 6 | `102.220.160.199` | 36 | 7.5% | Slovenia / Ljubljana / Ljubljana / Network | No apparent signal |
| 7 | `49.206.49.156` | 33 | 6.8% | India / Telangana / Hyderabad / Beam Telecom Pvt Ltd | No apparent signal |
| 8 | `70.228.75.227` | 22 | 4.6% | United States / California / Fremont / AT&T Services, Inc | No apparent signal |
| 9 | `220.132.31.71` | 14 | 2.9% | Taiwan / Kaohsiung / Kaohsiung / Chunghwa Telecom Co. Ltd. | No apparent signal |
| 10 | `151.101.218.73` | 14 | 2.9% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 11 | `57.144.103.32` | 14 | 2.9% | Argentina / Buenos Aires / El Talar / Meta Platforms Ireland Limited | No apparent signal |
| 12 | `91.231.89.0` | 13 | 2.7% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 13 | `18.221.179.104` | 12 | 2.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 14 | `91.196.152.206` | 12 | 2.5% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 15 | `45.198.224.125` | 12 | 2.5% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.47` | 110 | 60.8% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |
| 2 | `151.101.218.13` | 45 | 24.9% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 3 | `151.101.218.73` | 14 | 7.7% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 4 | `18.221.179.104` | 12 | 6.6% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
