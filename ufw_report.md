# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4349
- Unique source IPs: 2909
- Unique countries/cities (24h): 519
- Unique destination ports: 2053

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 1146 | 26.4% |
| 2 | `22` | 64 | 1.5% |
| 3 | `5060` | 30 | 0.7% |
| 4 | `53` | 24 | 0.6% |
| 5 | `3389` | 23 | 0.5% |
| 6 | `8080` | 20 | 0.5% |
| 7 | `161` | 17 | 0.4% |
| 8 | `8443` | 16 | 0.4% |
| 9 | `8888` | 15 | 0.3% |
| 10 | `8000` | 14 | 0.3% |
| 11 | `9000` | 13 | 0.3% |
| 12 | `3000` | 13 | 0.3% |
| 13 | `1433` | 13 | 0.3% |
| 14 | `3306` | 12 | 0.3% |
| 15 | `9200` | 12 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4044 | 93.0% |
| 2 | `UDP` | 302 | 6.9% |
| 3 | `47` | 2 | 0.0% |
| 4 | `132` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `62.60.144.110` | 52 | 1.2% |
| 2 | `3.131.24.55` | 14 | 0.3% |
| 3 | `3.147.122.184` | 12 | 0.3% |
| 4 | `34.228.104.231` | 12 | 0.3% |
| 5 | `151.101.218.13` | 12 | 0.3% |
| 6 | `91.196.152.222` | 11 | 0.3% |
| 7 | `91.196.152.35` | 11 | 0.3% |
| 8 | `100.28.153.226` | 11 | 0.3% |
| 9 | `91.230.168.190` | 11 | 0.3% |
| 10 | `18.119.209.50` | 11 | 0.3% |
| 11 | `85.217.149.27` | 11 | 0.3% |
| 12 | `47.94.197.173` | 11 | 0.3% |
| 13 | `3.15.230.87` | 10 | 0.2% |
| 14 | `195.184.76.220` | 10 | 0.2% |
| 15 | `100.49.117.77` | 10 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 4001 | 98.9% |
| 2 | `ACK+FIN+PSH` | 26 | 0.6% |
| 3 | `ACK+PSH` | 7 | 0.2% |
| 4 | `SYN+ECE+CWR` | 4 | 0.1% |
| 5 | `ACK` | 4 | 0.1% |
| 6 | `ACK+FIN` | 2 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4349 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `47.94.197.173` -> `23` | 11 | 0.3% |
| 2 | `193.46.255.86` -> `22` | 6 | 0.1% |
| 3 | `151.101.218.13` -> `53003` | 6 | 0.1% |
| 4 | `184.15.160.195` -> `16878` | 5 | 0.1% |
| 5 | `31.3.216.211` -> `3389` | 4 | 0.1% |
| 6 | `196.244.192.202` -> `22` | 4 | 0.1% |
| 7 | `62.210.114.99` -> `3389` | 4 | 0.1% |
| 8 | `125.25.232.87` -> `23` | 4 | 0.1% |
| 9 | `151.101.218.73` -> `51825` | 4 | 0.1% |
| 10 | `83.224.180.87` -> `23` | 4 | 0.1% |
| 11 | `2.180.188.203` -> `23` | 4 | 0.1% |
| 12 | `35.210.203.197` -> `15124` | 4 | 0.1% |
| 13 | `117.27.135.87` -> `8888` | 4 | 0.1% |
| 14 | `181.209.125.68` -> `23` | 4 | 0.1% |
| 15 | `170.245.201.22` -> `23` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-11-30 04:00:00:00 | 135 | 3.1% |
| 2026-11-30 05:00:00:00 | 180 | 4.1% |
| 2026-11-30 06:00:00:00 | 180 | 4.1% |
| 2026-11-30 07:00:00:00 | 179 | 4.1% |
| 2026-11-30 08:00:00:00 | 181 | 4.2% |
| 2026-11-30 09:00:00:00 | 177 | 4.1% |
| 2026-11-30 10:00:00:00 | 182 | 4.2% |
| 2026-11-30 11:00:00:00 | 181 | 4.2% |
| 2026-11-30 12:00:00:00 | 184 | 4.2% |
| 2026-11-30 13:00:00:00 | 178 | 4.1% |
| 2026-11-30 14:00:00:00 | 181 | 4.2% |
| 2026-11-30 15:00:00:00 | 181 | 4.2% |
| 2026-11-30 16:00:00:00 | 180 | 4.1% |
| 2026-11-30 17:00:00:00 | 190 | 4.4% |
| 2026-11-30 18:00:00:00 | 182 | 4.2% |
| 2026-11-30 19:00:00:00 | 178 | 4.1% |
| 2026-11-30 20:00:00:00 | 182 | 4.2% |
| 2026-11-30 21:00:00:00 | 180 | 4.1% |
| 2026-11-30 22:00:00:00 | 180 | 4.1% |
| 2026-11-30 23:00:00:00 | 179 | 4.1% |
| 2026-12-01 00:00:00:00 | 180 | 4.1% |
| 2026-12-01 01:00:00:00 | 187 | 4.3% |
| 2026-12-01 02:00:00:00 | 186 | 4.3% |
| 2026-12-01 03:00:00:00 | 180 | 4.1% |
| 2026-12-01 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Arak, Iran | 52 | 24.9% |
| 2 | Dublin, United States | 37 | 17.7% |
| 3 | Ashburn, United States | 33 | 15.8% |
| 4 | Roubaix, France | 22 | 10.5% |
| 5 | Buenos Aires, Argentina | 12 | 5.7% |
| 6 | Hillsboro, United States | 11 | 5.3% |
| 7 | Beauharnois, Canada | 11 | 5.3% |
| 8 | Beijing, China | 11 | 5.3% |
| 9 | Columbus, United States | 10 | 4.8% |
| 10 | Warrenton, United States | 10 | 4.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `62.60.144.110` | 52 | 24.9% | Iran / Markazi / Arak / Abr Baran Information Technologists LLC | No apparent signal |
| 2 | `3.131.24.55` | 14 | 6.7% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 3 | `3.147.122.184` | 12 | 5.7% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 4 | `34.228.104.231` | 12 | 5.7% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 5 | `151.101.218.13` | 12 | 5.7% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 6 | `91.196.152.222` | 11 | 5.3% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 7 | `91.196.152.35` | 11 | 5.3% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 8 | `100.28.153.226` | 11 | 5.3% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 9 | `91.230.168.190` | 11 | 5.3% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 10 | `18.119.209.50` | 11 | 5.3% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `85.217.149.27` | 11 | 5.3% | Canada / Quebec / Beauharnois / Modat B.V | No apparent signal |
| 12 | `47.94.197.173` | 11 | 5.3% | China / Beijing / Beijing / Aliyun Computing Co., LTD | Hosting/Cloud (alibaba) |
| 13 | `3.15.230.87` | 10 | 4.8% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 14 | `195.184.76.220` | 10 | 4.8% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 15 | `100.49.117.77` | 10 | 4.8% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `3.131.24.55` | 14 | 13.6% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 2 | `3.147.122.184` | 12 | 11.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 3 | `34.228.104.231` | 12 | 11.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `151.101.218.13` | 12 | 11.7% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 5 | `100.28.153.226` | 11 | 10.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 6 | `18.119.209.50` | 11 | 10.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 7 | `47.94.197.173` | 11 | 10.7% | Hosting/Cloud (alibaba) | China / Beijing / Beijing / Aliyun Computing Co., LTD |
| 8 | `3.15.230.87` | 10 | 9.7% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |
| 9 | `100.49.117.77` | 10 | 9.7% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
