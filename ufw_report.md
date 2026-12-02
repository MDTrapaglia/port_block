# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4382
- Unique source IPs: 2795
- Unique countries/cities (24h): 494
- Unique destination ports: 1926

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 1096 | 25.0% |
| 2 | `22` | 63 | 1.4% |
| 3 | `3389` | 35 | 0.8% |
| 4 | `53` | 28 | 0.6% |
| 5 | `8080` | 26 | 0.6% |
| 6 | `1433` | 25 | 0.6% |
| 7 | `5060` | 24 | 0.5% |
| 8 | `2222` | 23 | 0.5% |
| 9 | `3306` | 21 | 0.5% |
| 10 | `465` | 16 | 0.4% |
| 11 | `8888` | 15 | 0.3% |
| 12 | `161` | 15 | 0.3% |
| 13 | `8088` | 15 | 0.3% |
| 14 | `21` | 14 | 0.3% |
| 15 | `27017` | 14 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4033 | 92.0% |
| 2 | `UDP` | 339 | 7.7% |
| 3 | `47` | 4 | 0.1% |
| 4 | `132` | 4 | 0.1% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.168` | 116 | 2.6% |
| 2 | `43.108.97.147` | 15 | 0.3% |
| 3 | `34.228.104.231` | 12 | 0.3% |
| 4 | `100.49.117.77` | 12 | 0.3% |
| 5 | `85.217.149.27` | 12 | 0.3% |
| 6 | `23.64.58.36` | 11 | 0.3% |
| 7 | `91.196.152.123` | 10 | 0.2% |
| 8 | `100.50.17.159` | 10 | 0.2% |
| 9 | `91.196.152.222` | 10 | 0.2% |
| 10 | `94.156.152.46` | 10 | 0.2% |
| 11 | `91.196.152.35` | 9 | 0.2% |
| 12 | `3.147.122.184` | 9 | 0.2% |
| 13 | `91.231.89.72` | 9 | 0.2% |
| 14 | `5.255.127.230` | 9 | 0.2% |
| 15 | `91.231.89.224` | 9 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3951 | 98.0% |
| 2 | `ACK+FIN+PSH` | 50 | 1.2% |
| 3 | `ACK+PSH` | 15 | 0.4% |
| 4 | `ACK+FIN` | 11 | 0.3% |
| 5 | `SYN+ECE+CWR` | 3 | 0.1% |
| 6 | `ACK` | 3 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4382 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `180.115.168.246` -> `23` | 8 | 0.2% |
| 2 | `216.180.246.168` -> `515` | 8 | 0.2% |
| 3 | `104.238.118.239` -> `23` | 7 | 0.2% |
| 4 | `216.180.246.168` -> `502` | 7 | 0.2% |
| 5 | `216.180.246.168` -> `657` | 7 | 0.2% |
| 6 | `216.180.246.168` -> `666` | 7 | 0.2% |
| 7 | `216.180.246.168` -> `667` | 7 | 0.2% |
| 8 | `138.121.204.40` -> `23` | 6 | 0.1% |
| 9 | `202.112.237.201` -> `53` | 6 | 0.1% |
| 10 | `41.232.211.143` -> `37777` | 6 | 0.1% |
| 11 | `216.180.246.168` -> `523` | 6 | 0.1% |
| 12 | `216.180.246.168` -> `554` | 6 | 0.1% |
| 13 | `216.180.246.168` -> `555` | 6 | 0.1% |
| 14 | `178.20.210.152` -> `1723` | 5 | 0.1% |
| 15 | `62.210.114.99` -> `3389` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-01 04:00:00:00 | 133 | 3.0% |
| 2026-12-01 05:00:00:00 | 182 | 4.2% |
| 2026-12-01 06:00:00:00 | 178 | 4.1% |
| 2026-12-01 07:00:00:00 | 182 | 4.2% |
| 2026-12-01 08:00:00:00 | 180 | 4.1% |
| 2026-12-01 09:00:00:00 | 179 | 4.1% |
| 2026-12-01 10:00:00:00 | 181 | 4.1% |
| 2026-12-01 11:00:00:00 | 180 | 4.1% |
| 2026-12-01 12:00:00:00 | 179 | 4.1% |
| 2026-12-01 13:00:00:00 | 181 | 4.1% |
| 2026-12-01 14:00:00:00 | 191 | 4.4% |
| 2026-12-01 15:00:00:00 | 194 | 4.4% |
| 2026-12-01 16:00:00:00 | 181 | 4.1% |
| 2026-12-01 17:00:00:00 | 180 | 4.1% |
| 2026-12-01 18:00:00:00 | 180 | 4.1% |
| 2026-12-01 19:00:00:00 | 207 | 4.7% |
| 2026-12-01 20:00:00:00 | 180 | 4.1% |
| 2026-12-01 21:00:00:00 | 188 | 4.3% |
| 2026-12-01 22:00:00:00 | 180 | 4.1% |
| 2026-12-01 23:00:00:00 | 180 | 4.1% |
| 2026-12-02 00:00:00:00 | 179 | 4.1% |
| 2026-12-02 01:00:00:00 | 181 | 4.1% |
| 2026-12-02 02:00:00:00 | 178 | 4.1% |
| 2026-12-02 03:00:00:00 | 181 | 4.1% |
| 2026-12-02 04:00:00:00 | 47 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 116 | 44.1% |
| 2 | Ashburn, United States | 34 | 12.9% |
| 3 | Roubaix, France | 29 | 11.0% |
| 4 | Gravelines, France | 18 | 6.8% |
| 5 | Seoul, South Korea | 15 | 5.7% |
| 6 | Beauharnois, Canada | 12 | 4.6% |
| 7 | Buenos Aires, Argentina | 11 | 4.2% |
| 8 | Centurion, South Africa | 10 | 3.8% |
| 9 | Dublin, United States | 9 | 3.4% |
| 10 | Dronten, The Netherlands | 9 | 3.4% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.168` | 116 | 44.1% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |
| 2 | `43.108.97.147` | 15 | 5.7% | South Korea / Seoul / Seoul / Alibaba.com LLC | Hosting/Cloud (alibaba) |
| 3 | `34.228.104.231` | 12 | 4.6% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 4 | `100.49.117.77` | 12 | 4.6% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 5 | `85.217.149.27` | 12 | 4.6% | Canada / Quebec / Beauharnois / Modat B.V | No apparent signal |
| 6 | `23.64.58.36` | 11 | 4.2% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. | CDN/Edge (akamai) |
| 7 | `91.196.152.123` | 10 | 3.8% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 8 | `100.50.17.159` | 10 | 3.8% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 9 | `91.196.152.222` | 10 | 3.8% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 10 | `94.156.152.46` | 10 | 3.8% | South Africa / Gauteng / Centurion / Internet Magnate (Pty) Ltd | No apparent signal |
| 11 | `91.196.152.35` | 9 | 3.4% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 12 | `3.147.122.184` | 9 | 3.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 13 | `91.231.89.72` | 9 | 3.4% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 14 | `5.255.127.230` | 9 | 3.4% | The Netherlands / Flevoland / Dronten / TIG | No apparent signal |
| 15 | `91.231.89.224` | 9 | 3.4% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.168` | 116 | 62.7% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |
| 2 | `43.108.97.147` | 15 | 8.1% | Hosting/Cloud (alibaba) | South Korea / Seoul / Seoul / Alibaba.com LLC |
| 3 | `34.228.104.231` | 12 | 6.5% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `100.49.117.77` | 12 | 6.5% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 5 | `23.64.58.36` | 11 | 5.9% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. |
| 6 | `100.50.17.159` | 10 | 5.4% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 7 | `3.147.122.184` | 9 | 4.9% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
