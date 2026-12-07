# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4361
- Unique source IPs: 2765
- Unique countries/cities (24h): 378
- Unique destination ports: 2154

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 580 | 13.3% |
| 2 | `22` | 75 | 1.7% |
| 3 | `3389` | 37 | 0.8% |
| 4 | `8080` | 33 | 0.8% |
| 5 | `53` | 30 | 0.7% |
| 6 | `5060` | 28 | 0.6% |
| 7 | `3000` | 24 | 0.6% |
| 8 | `8081` | 22 | 0.5% |
| 9 | `8443` | 21 | 0.5% |
| 10 | `3306` | 20 | 0.5% |
| 11 | `2222` | 20 | 0.5% |
| 12 | `389` | 19 | 0.4% |
| 13 | `1433` | 18 | 0.4% |
| 14 | `8888` | 17 | 0.4% |
| 15 | `1723` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3946 | 90.5% |
| 2 | `UDP` | 410 | 9.4% |
| 3 | `47` | 3 | 0.1% |
| 4 | `41` | 1 | 0.0% |
| 5 | `132` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `70.32.86.195` | 53 | 1.2% |
| 2 | `45.198.224.125` | 18 | 0.4% |
| 3 | `102.220.163.206` | 17 | 0.4% |
| 4 | `2.22.149.161` | 15 | 0.3% |
| 5 | `85.217.149.27` | 14 | 0.3% |
| 6 | `18.190.15.50` | 11 | 0.3% |
| 7 | `100.49.117.77` | 11 | 0.3% |
| 8 | `192.207.105.196` | 11 | 0.3% |
| 9 | `2.22.149.163` | 11 | 0.3% |
| 10 | `18.221.179.104` | 10 | 0.2% |
| 11 | `52.20.198.190` | 10 | 0.2% |
| 12 | `91.148.190.70` | 10 | 0.2% |
| 13 | `35.169.206.177` | 10 | 0.2% |
| 14 | `18.119.209.50` | 10 | 0.2% |
| 15 | `18.217.208.51` | 10 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3885 | 98.5% |
| 2 | `ACK+FIN+PSH` | 39 | 1.0% |
| 3 | `ACK+PSH` | 13 | 0.3% |
| 4 | `SYN+ECE+CWR` | 5 | 0.1% |
| 5 | `ACK+FIN` | 4 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4361 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `70.32.86.195` -> `23` | 53 | 1.2% |
| 2 | `93.123.109.6` -> `1723` | 7 | 0.2% |
| 3 | `151.243.11.230` -> `53` | 6 | 0.1% |
| 4 | `45.198.224.125` -> `2087` | 5 | 0.1% |
| 5 | `177.126.150.121` -> `23` | 5 | 0.1% |
| 6 | `45.198.224.125` -> `8081` | 5 | 0.1% |
| 7 | `167.94.146.55` -> `49668` | 5 | 0.1% |
| 8 | `3.162.185.79` -> `61887` | 5 | 0.1% |
| 9 | `154.58.4.13` -> `5060` | 4 | 0.1% |
| 10 | `62.210.114.99` -> `3389` | 4 | 0.1% |
| 11 | `191.7.19.181` -> `23` | 4 | 0.1% |
| 12 | `45.198.224.125` -> `9090` | 4 | 0.1% |
| 13 | `159.65.233.253` -> `23` | 4 | 0.1% |
| 14 | `45.198.224.125` -> `8080` | 4 | 0.1% |
| 15 | `182.239.112.67` -> `23` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-06 04:00:00:00 | 133 | 3.0% |
| 2026-12-06 05:00:00:00 | 181 | 4.2% |
| 2026-12-06 06:00:00:00 | 180 | 4.1% |
| 2026-12-06 07:00:00:00 | 180 | 4.1% |
| 2026-12-06 08:00:00:00 | 180 | 4.1% |
| 2026-12-06 09:00:00:00 | 180 | 4.1% |
| 2026-12-06 10:00:00:00 | 179 | 4.1% |
| 2026-12-06 11:00:00:00 | 180 | 4.1% |
| 2026-12-06 12:00:00:00 | 193 | 4.4% |
| 2026-12-06 13:00:00:00 | 181 | 4.2% |
| 2026-12-06 14:00:00:00 | 179 | 4.1% |
| 2026-12-06 15:00:00:00 | 181 | 4.2% |
| 2026-12-06 16:00:00:00 | 179 | 4.1% |
| 2026-12-06 17:00:00:00 | 179 | 4.1% |
| 2026-12-06 18:00:00:00 | 180 | 4.1% |
| 2026-12-06 19:00:00:00 | 204 | 4.7% |
| 2026-12-06 20:00:00:00 | 180 | 4.1% |
| 2026-12-06 21:00:00:00 | 188 | 4.3% |
| 2026-12-06 22:00:00:00 | 180 | 4.1% |
| 2026-12-06 23:00:00:00 | 179 | 4.1% |
| 2026-12-07 00:00:00:00 | 179 | 4.1% |
| 2026-12-07 01:00:00:00 | 181 | 4.2% |
| 2026-12-07 02:00:00:00 | 181 | 4.2% |
| 2026-12-07 03:00:00:00 | 179 | 4.1% |
| 2026-12-07 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Ashburn, United States | 84 | 38.0% |
| 2 | Dublin, United States | 41 | 18.6% |
| 3 | Buenos Aires, Argentina | 26 | 11.8% |
| 4 | Stockholm, Sweden | 18 | 8.1% |
| 5 | Ljubljana, Slovenia | 17 | 7.7% |
| 6 | Beauharnois, Canada | 14 | 6.3% |
| 7 | Newburyport, United States | 11 | 5.0% |
| 8 | Sofia, Bulgaria | 10 | 4.5% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `70.32.86.195` | 53 | 24.0% | United States / Virginia / Ashburn / GoDaddy.com, LLC | No apparent signal |
| 2 | `45.198.224.125` | 18 | 8.1% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 3 | `102.220.163.206` | 17 | 7.7% | Slovenia / Ljubljana / Ljubljana / Network | No apparent signal |
| 4 | `2.22.149.161` | 15 | 6.8% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 5 | `85.217.149.27` | 14 | 6.3% | Canada / Quebec / Beauharnois / Modat B.V | No apparent signal |
| 6 | `18.190.15.50` | 11 | 5.0% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 7 | `100.49.117.77` | 11 | 5.0% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 8 | `192.207.105.196` | 11 | 5.0% | United States / Massachusetts / Newburyport / Searchlight Cyber LLC | Hosting/Cloud (ovh) |
| 9 | `2.22.149.163` | 11 | 5.0% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 10 | `18.221.179.104` | 10 | 4.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `52.20.198.190` | 10 | 4.5% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 12 | `91.148.190.70` | 10 | 4.5% | Bulgaria / Sofia-Capital / Sofia / Tamatiya EOOD | No apparent signal |
| 13 | `35.169.206.177` | 10 | 4.5% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 14 | `18.119.209.50` | 10 | 4.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `18.217.208.51` | 10 | 4.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `2.22.149.161` | 15 | 13.8% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 2 | `18.190.15.50` | 11 | 10.1% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 3 | `100.49.117.77` | 11 | 10.1% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `192.207.105.196` | 11 | 10.1% | Hosting/Cloud (ovh) | United States / Massachusetts / Newburyport / Searchlight Cyber LLC |
| 5 | `2.22.149.163` | 11 | 10.1% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 6 | `18.221.179.104` | 10 | 9.2% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 7 | `52.20.198.190` | 10 | 9.2% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 8 | `35.169.206.177` | 10 | 9.2% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 9 | `18.119.209.50` | 10 | 9.2% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 10 | `18.217.208.51` | 10 | 9.2% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
