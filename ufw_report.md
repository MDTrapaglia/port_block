# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4365
- Unique source IPs: 2721
- Unique countries/cities (24h): 390
- Unique destination ports: 2313

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 560 | 12.8% |
| 2 | `22` | 48 | 1.1% |
| 3 | `3389` | 33 | 0.8% |
| 4 | `8080` | 31 | 0.7% |
| 5 | `53` | 30 | 0.7% |
| 6 | `5060` | 29 | 0.7% |
| 7 | `8443` | 21 | 0.5% |
| 8 | `8888` | 19 | 0.4% |
| 9 | `8000` | 18 | 0.4% |
| 10 | `161` | 18 | 0.4% |
| 11 | `443` | 17 | 0.4% |
| 12 | `3000` | 17 | 0.4% |
| 13 | `2222` | 16 | 0.4% |
| 14 | `8081` | 14 | 0.3% |
| 15 | `27017` | 14 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3946 | 90.4% |
| 2 | `UDP` | 407 | 9.3% |
| 3 | `132` | 6 | 0.1% |
| 4 | `47` | 4 | 0.1% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.90` | 19 | 0.4% |
| 2 | `45.198.224.125` | 15 | 0.3% |
| 3 | `2.22.149.163` | 12 | 0.3% |
| 4 | `3.131.24.55` | 11 | 0.3% |
| 5 | `91.230.168.129` | 11 | 0.3% |
| 6 | `91.196.152.123` | 11 | 0.3% |
| 7 | `3.15.230.87` | 11 | 0.3% |
| 8 | `2.23.164.89` | 11 | 0.3% |
| 9 | `91.196.152.190` | 10 | 0.2% |
| 10 | `3.147.122.184` | 10 | 0.2% |
| 11 | `18.221.179.104` | 10 | 0.2% |
| 12 | `91.231.89.130` | 10 | 0.2% |
| 13 | `195.184.76.243` | 10 | 0.2% |
| 14 | `151.243.11.230` | 10 | 0.2% |
| 15 | `195.184.76.62` | 10 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3857 | 97.7% |
| 2 | `ACK+PSH` | 39 | 1.0% |
| 3 | `ACK+FIN+PSH` | 37 | 0.9% |
| 4 | `ACK+FIN` | 7 | 0.2% |
| 5 | `SYN+ECE+CWR` | 6 | 0.2% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4365 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `151.243.11.230` -> `53` | 9 | 0.2% |
| 2 | `2.23.164.89` -> `49159` | 8 | 0.2% |
| 3 | `2.23.164.76` -> `49285` | 7 | 0.2% |
| 4 | `216.180.246.90` -> `1129` | 6 | 0.1% |
| 5 | `2.23.164.186` -> `49245` | 6 | 0.1% |
| 6 | `216.180.246.90` -> `1122` | 5 | 0.1% |
| 7 | `170.81.62.52` -> `23` | 5 | 0.1% |
| 8 | `45.198.224.125` -> `2087` | 4 | 0.1% |
| 9 | `223.151.75.175` -> `23` | 4 | 0.1% |
| 10 | `105.184.30.156` -> `23` | 4 | 0.1% |
| 11 | `45.198.224.125` -> `8080` | 4 | 0.1% |
| 12 | `195.211.191.112` -> `623` | 4 | 0.1% |
| 13 | `45.198.224.125` -> `9090` | 4 | 0.1% |
| 14 | `45.198.224.251` -> `53` | 4 | 0.1% |
| 15 | `216.180.246.90` -> `1111` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-03 04:00:00:00 | 135 | 3.1% |
| 2026-12-03 05:00:00:00 | 180 | 4.1% |
| 2026-12-03 06:00:00:00 | 179 | 4.1% |
| 2026-12-03 07:00:00:00 | 181 | 4.1% |
| 2026-12-03 08:00:00:00 | 179 | 4.1% |
| 2026-12-03 09:00:00:00 | 181 | 4.1% |
| 2026-12-03 10:00:00:00 | 178 | 4.1% |
| 2026-12-03 11:00:00:00 | 182 | 4.2% |
| 2026-12-03 12:00:00:00 | 180 | 4.1% |
| 2026-12-03 13:00:00:00 | 194 | 4.4% |
| 2026-12-03 14:00:00:00 | 196 | 4.5% |
| 2026-12-03 15:00:00:00 | 180 | 4.1% |
| 2026-12-03 16:00:00:00 | 179 | 4.1% |
| 2026-12-03 17:00:00:00 | 182 | 4.2% |
| 2026-12-03 18:00:00:00 | 180 | 4.1% |
| 2026-12-03 19:00:00:00 | 180 | 4.1% |
| 2026-12-03 20:00:00:00 | 180 | 4.1% |
| 2026-12-03 21:00:00:00 | 180 | 4.1% |
| 2026-12-03 22:00:00:00 | 180 | 4.1% |
| 2026-12-03 23:00:00:00 | 180 | 4.1% |
| 2026-12-04 00:00:00:00 | 179 | 4.1% |
| 2026-12-04 01:00:00:00 | 180 | 4.1% |
| 2026-12-04 02:00:00:00 | 179 | 4.1% |
| 2026-12-04 03:00:00:00 | 194 | 4.4% |
| 2026-12-04 04:00:00:00 | 47 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Dublin, United States | 31 | 18.1% |
| 2 | Buenos Aires, Argentina | 23 | 13.5% |
| 3 | Roubaix, France | 21 | 12.3% |
| 4 | Warrenton, United States | 20 | 11.7% |
| 5 | Massy, France | 19 | 11.1% |
| 6 | Stockholm, Sweden | 15 | 8.8% |
| 7 | Hillsboro, United States | 11 | 6.4% |
| 8 | Columbus, United States | 11 | 6.4% |
| 9 | Gravelines, France | 10 | 5.8% |
| 10 | Frankfurt am Main, Germany | 10 | 5.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.90` | 19 | 11.1% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |
| 2 | `45.198.224.125` | 15 | 8.8% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 3 | `2.22.149.163` | 12 | 7.0% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 4 | `3.131.24.55` | 11 | 6.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 5 | `91.230.168.129` | 11 | 6.4% | United States / Oregon / Hillsboro / ONYPHE | No apparent signal |
| 6 | `91.196.152.123` | 11 | 6.4% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 7 | `3.15.230.87` | 11 | 6.4% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 8 | `2.23.164.89` | 11 | 6.4% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 9 | `91.196.152.190` | 10 | 5.8% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 10 | `3.147.122.184` | 10 | 5.8% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `18.221.179.104` | 10 | 5.8% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 12 | `91.231.89.130` | 10 | 5.8% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 13 | `195.184.76.243` | 10 | 5.8% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 14 | `151.243.11.230` | 10 | 5.8% | Germany / Hesse / Frankfurt am Main / Private Customer | No apparent signal |
| 15 | `195.184.76.62` | 10 | 5.8% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.90` | 19 | 22.6% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |
| 2 | `2.22.149.163` | 12 | 14.3% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 3 | `3.131.24.55` | 11 | 13.1% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 4 | `3.15.230.87` | 11 | 13.1% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |
| 5 | `2.23.164.89` | 11 | 13.1% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 6 | `3.147.122.184` | 10 | 11.9% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 7 | `18.221.179.104` | 10 | 11.9% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
