# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4335
- Unique source IPs: 2475
- Unique countries/cities (24h): 326
- Unique destination ports: 2314

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 295 | 6.8% |
| 2 | `22` | 61 | 1.4% |
| 3 | `5060` | 34 | 0.8% |
| 4 | `3389` | 31 | 0.7% |
| 5 | `8080` | 28 | 0.6% |
| 6 | `53` | 27 | 0.6% |
| 7 | `8443` | 26 | 0.6% |
| 8 | `161` | 25 | 0.6% |
| 9 | `3306` | 23 | 0.5% |
| 10 | `33435` | 22 | 0.5% |
| 11 | `8081` | 19 | 0.4% |
| 12 | `21` | 18 | 0.4% |
| 13 | `3000` | 17 | 0.4% |
| 14 | `1723` | 16 | 0.4% |
| 15 | `8000` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3894 | 89.8% |
| 2 | `UDP` | 433 | 10.0% |
| 3 | `47` | 4 | 0.1% |
| 4 | `132` | 4 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `62.210.114.99` | 160 | 3.7% |
| 2 | `216.180.246.22` | 149 | 3.4% |
| 3 | `45.198.224.125` | 16 | 0.4% |
| 4 | `31.184.195.246` | 14 | 0.3% |
| 5 | `204.76.203.231` | 13 | 0.3% |
| 6 | `52.20.198.190` | 12 | 0.3% |
| 7 | `2.23.164.88` | 12 | 0.3% |
| 8 | `86.54.31.36` | 12 | 0.3% |
| 9 | `18.190.15.50` | 11 | 0.3% |
| 10 | `3.15.230.87` | 10 | 0.2% |
| 11 | `3.131.24.55` | 10 | 0.2% |
| 12 | `91.231.89.238` | 10 | 0.2% |
| 13 | `195.184.76.49` | 10 | 0.2% |
| 14 | `195.184.76.198` | 10 | 0.2% |
| 15 | `91.196.152.190` | 10 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3868 | 99.3% |
| 2 | `ACK+PSH` | 11 | 0.3% |
| 3 | `ACK+FIN+PSH` | 11 | 0.3% |
| 4 | `ACK+FIN` | 2 | 0.1% |
| 5 | `SYN+ECE+CWR` | 2 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4335 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.22` -> `2095` | 8 | 0.2% |
| 2 | `165.101.231.130` -> `5080` | 7 | 0.2% |
| 3 | `216.180.246.22` -> `1883` | 7 | 0.2% |
| 4 | `216.180.246.22` -> `2077` | 7 | 0.2% |
| 5 | `216.180.246.22` -> `2080` | 7 | 0.2% |
| 6 | `216.180.246.22` -> `2100` | 7 | 0.2% |
| 7 | `216.180.246.22` -> `2223` | 7 | 0.2% |
| 8 | `216.180.246.22` -> `4343` | 7 | 0.2% |
| 9 | `216.180.246.22` -> `4430` | 7 | 0.2% |
| 10 | `216.180.246.22` -> `5357` | 7 | 0.2% |
| 11 | `178.20.210.152` -> `1723` | 6 | 0.1% |
| 12 | `170.245.251.51` -> `23` | 6 | 0.1% |
| 13 | `2.23.164.88` -> `50830` | 6 | 0.1% |
| 14 | `2.23.164.88` -> `50829` | 6 | 0.1% |
| 15 | `216.180.246.22` -> `5005` | 6 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-07 04:00:00:00 | 135 | 3.1% |
| 2026-12-07 05:00:00:00 | 194 | 4.5% |
| 2026-12-07 06:00:00:00 | 180 | 4.2% |
| 2026-12-07 07:00:00:00 | 180 | 4.2% |
| 2026-12-07 08:00:00:00 | 180 | 4.2% |
| 2026-12-07 09:00:00:00 | 178 | 4.1% |
| 2026-12-07 10:00:00:00 | 181 | 4.2% |
| 2026-12-07 11:00:00:00 | 181 | 4.2% |
| 2026-12-07 12:00:00:00 | 178 | 4.1% |
| 2026-12-07 13:00:00:00 | 180 | 4.2% |
| 2026-12-07 14:00:00:00 | 181 | 4.2% |
| 2026-12-07 15:00:00:00 | 181 | 4.2% |
| 2026-12-07 16:00:00:00 | 180 | 4.2% |
| 2026-12-07 17:00:00:00 | 177 | 4.1% |
| 2026-12-07 18:00:00:00 | 181 | 4.2% |
| 2026-12-07 19:00:00:00 | 182 | 4.2% |
| 2026-12-07 20:00:00:00 | 179 | 4.1% |
| 2026-12-07 21:00:00:00 | 181 | 4.2% |
| 2026-12-07 22:00:00:00 | 179 | 4.1% |
| 2026-12-07 23:00:00:00 | 181 | 4.2% |
| 2026-12-08 00:00:00:00 | 180 | 4.2% |
| 2026-12-08 01:00:00:00 | 177 | 4.1% |
| 2026-12-08 02:00:00:00 | 183 | 4.2% |
| 2026-12-08 03:00:00:00 | 179 | 4.1% |
| 2026-12-08 04:00:00:00 | 47 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Paris, France | 160 | 34.9% |
| 2 | Massy, France | 149 | 32.5% |
| 3 | Dublin, United States | 21 | 4.6% |
| 4 | Warrenton, United States | 20 | 4.4% |
| 5 | Stockholm, Sweden | 16 | 3.5% |
| 6 | St Petersburg, Russia | 14 | 3.1% |
| 7 | Eygelshoven, The Netherlands | 13 | 2.8% |
| 8 | Ashburn, United States | 12 | 2.6% |
| 9 | Buenos Aires, Argentina | 12 | 2.6% |
| 10 | Amsterdam, The Netherlands | 12 | 2.6% |
| 11 | Columbus, United States | 10 | 2.2% |
| 12 | Gravelines, France | 10 | 2.2% |
| 13 | Roubaix, France | 10 | 2.2% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `62.210.114.99` | 160 | 34.9% | France / Île-de-France / Paris / Online SAS | Hosting/Cloud (scaleway) |
| 2 | `216.180.246.22` | 149 | 32.5% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 3 | `45.198.224.125` | 16 | 3.5% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 4 | `31.184.195.246` | 14 | 3.1% | Russia / St.-Petersburg / St Petersburg / PIN DC | No apparent signal |
| 5 | `204.76.203.231` | 13 | 2.8% | The Netherlands / Limburg / Eygelshoven / Intelligence Hosting LLC | No apparent signal |
| 6 | `52.20.198.190` | 12 | 2.6% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 7 | `2.23.164.88` | 12 | 2.6% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 8 | `86.54.31.36` | 12 | 2.6% | The Netherlands / North Holland / Amsterdam / ADSL: Circle IT Solutions Limited | No apparent signal |
| 9 | `18.190.15.50` | 11 | 2.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `3.15.230.87` | 10 | 2.2% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `3.131.24.55` | 10 | 2.2% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 12 | `91.231.89.238` | 10 | 2.2% | France / Hauts-de-France / Gravelines / ONYPHE | No apparent signal |
| 13 | `195.184.76.49` | 10 | 2.2% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 14 | `195.184.76.198` | 10 | 2.2% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 15 | `91.196.152.190` | 10 | 2.2% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `62.210.114.99` | 160 | 44.0% | Hosting/Cloud (scaleway) | France / Île-de-France / Paris / Online SAS |
| 2 | `216.180.246.22` | 149 | 40.9% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 3 | `52.20.198.190` | 12 | 3.3% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `2.23.164.88` | 12 | 3.3% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 5 | `18.190.15.50` | 11 | 3.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `3.15.230.87` | 10 | 2.7% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |
| 7 | `3.131.24.55` | 10 | 2.7% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
