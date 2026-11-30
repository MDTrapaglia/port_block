# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4373
- Unique source IPs: 2788
- Unique countries/cities (24h): 499
- Unique destination ports: 1988

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 977 | 22.3% |
| 2 | `22` | 53 | 1.2% |
| 3 | `3389` | 37 | 0.8% |
| 4 | `8080` | 35 | 0.8% |
| 5 | `5060` | 35 | 0.8% |
| 6 | `8443` | 20 | 0.5% |
| 7 | `1433` | 20 | 0.5% |
| 8 | `8081` | 18 | 0.4% |
| 9 | `53` | 17 | 0.4% |
| 10 | `8888` | 15 | 0.3% |
| 11 | `123` | 15 | 0.3% |
| 12 | `5555` | 14 | 0.3% |
| 13 | `3306` | 14 | 0.3% |
| 14 | `161` | 14 | 0.3% |
| 15 | `2222` | 13 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4055 | 92.7% |
| 2 | `UDP` | 313 | 7.2% |
| 3 | `47` | 3 | 0.1% |
| 4 | `132` | 2 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `209.127.180.210` | 116 | 2.7% |
| 2 | `216.180.246.70` | 104 | 2.4% |
| 3 | `79.124.40.186` | 20 | 0.5% |
| 4 | `216.249.4.20` | 18 | 0.4% |
| 5 | `45.198.224.125` | 16 | 0.4% |
| 6 | `151.101.218.13` | 16 | 0.4% |
| 7 | `100.28.153.226` | 14 | 0.3% |
| 8 | `2.22.149.153` | 14 | 0.3% |
| 9 | `3.131.24.55` | 11 | 0.3% |
| 10 | `34.228.104.231` | 11 | 0.3% |
| 11 | `93.174.95.106` | 11 | 0.3% |
| 12 | `157.230.12.173` | 11 | 0.3% |
| 13 | `18.190.15.50` | 10 | 0.2% |
| 14 | `18.221.179.104` | 10 | 0.2% |
| 15 | `195.184.76.49` | 10 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3983 | 98.2% |
| 2 | `ACK+FIN+PSH` | 45 | 1.1% |
| 3 | `ACK+PSH` | 15 | 0.4% |
| 4 | `ACK+FIN` | 8 | 0.2% |
| 5 | `SYN+ECE+CWR` | 4 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4372 | 100.0% |
| 2 | `wlan0` | 1 | 0.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.249.4.20` -> `23` | 18 | 0.4% |
| 2 | `216.180.246.70` -> `7500` | 9 | 0.2% |
| 3 | `62.210.114.99` -> `3389` | 8 | 0.2% |
| 4 | `104.238.118.239` -> `23` | 7 | 0.2% |
| 5 | `2.23.164.169` -> `64525` | 7 | 0.2% |
| 6 | `119.73.126.30` -> `23` | 7 | 0.2% |
| 7 | `105.184.151.191` -> `23` | 7 | 0.2% |
| 8 | `216.180.246.70` -> `7089` | 6 | 0.1% |
| 9 | `216.180.246.70` -> `7384` | 6 | 0.1% |
| 10 | `37.55.8.88` -> `23` | 6 | 0.1% |
| 11 | `216.180.246.70` -> `7400` | 6 | 0.1% |
| 12 | `216.180.246.70` -> `7546` | 6 | 0.1% |
| 13 | `170.51.241.186` -> `64807` | 6 | 0.1% |
| 14 | `216.180.246.70` -> `7088` | 5 | 0.1% |
| 15 | `216.180.246.70` -> `7170` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-11-29 04:00:00:00 | 134 | 3.1% |
| 2026-11-29 05:00:00:00 | 177 | 4.0% |
| 2026-11-29 06:00:00:00 | 196 | 4.5% |
| 2026-11-29 07:00:00:00 | 189 | 4.3% |
| 2026-11-29 08:00:00:00 | 180 | 4.1% |
| 2026-11-29 09:00:00:00 | 180 | 4.1% |
| 2026-11-29 10:00:00:00 | 180 | 4.1% |
| 2026-11-29 11:00:00:00 | 199 | 4.6% |
| 2026-11-29 12:00:00:00 | 180 | 4.1% |
| 2026-11-29 13:00:00:00 | 179 | 4.1% |
| 2026-11-29 14:00:00:00 | 179 | 4.1% |
| 2026-11-29 15:00:00:00 | 182 | 4.2% |
| 2026-11-29 16:00:00:00 | 180 | 4.1% |
| 2026-11-29 17:00:00:00 | 178 | 4.1% |
| 2026-11-29 18:00:00:00 | 182 | 4.2% |
| 2026-11-29 19:00:00:00 | 180 | 4.1% |
| 2026-11-29 20:00:00:00 | 179 | 4.1% |
| 2026-11-29 21:00:00:00 | 179 | 4.1% |
| 2026-11-29 22:00:00:00 | 182 | 4.2% |
| 2026-11-29 23:00:00:00 | 180 | 4.1% |
| 2026-11-30 00:00:00:00 | 180 | 4.1% |
| 2026-11-30 01:00:00:00 | 193 | 4.4% |
| 2026-11-30 02:00:00:00 | 180 | 4.1% |
| 2026-11-30 03:00:00:00 | 179 | 4.1% |
| 2026-11-30 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Buffalo, United States | 116 | 29.6% |
| 2 | Massy, France | 104 | 26.5% |
| 3 | Dublin, United States | 31 | 7.9% |
| 4 | Buenos Aires, Argentina | 30 | 7.7% |
| 5 | Ashburn, United States | 25 | 6.4% |
| 6 | Sopot, Bulgaria | 20 | 5.1% |
| 7 | Mississauga, Canada | 18 | 4.6% |
| 8 | Stockholm, Sweden | 16 | 4.1% |
| 9 | Amsterdam, Netherlands | 11 | 2.8% |
| 10 | North Bergen, United States | 11 | 2.8% |
| 11 | Warrenton, United States | 10 | 2.6% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `209.127.180.210` | 116 | 29.6% | United States / New York / Buffalo / ServerMania Inc | No apparent signal |
| 2 | `216.180.246.70` | 104 | 26.5% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 3 | `79.124.40.186` | 20 | 5.1% | Bulgaria / Plovdiv / Sopot / Tamatiya EOOD | No apparent signal |
| 4 | `216.249.4.20` | 18 | 4.6% | Canada / Ontario / Mississauga / Pathway Communications | No apparent signal |
| 5 | `45.198.224.125` | 16 | 4.1% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 6 | `151.101.218.13` | 16 | 4.1% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 7 | `100.28.153.226` | 14 | 3.6% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 8 | `2.22.149.153` | 14 | 3.6% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 9 | `3.131.24.55` | 11 | 2.8% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `34.228.104.231` | 11 | 2.8% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 11 | `93.174.95.106` | 11 | 2.8% | Netherlands / North Holland / Amsterdam / IP Volume inc | No apparent signal |
| 12 | `157.230.12.173` | 11 | 2.8% | United States / New Jersey / North Bergen / DigitalOcean, LLC | Hosting/Cloud (digitalocean) |
| 13 | `18.190.15.50` | 10 | 2.6% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 14 | `18.221.179.104` | 10 | 2.6% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `195.184.76.49` | 10 | 2.6% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.70` | 104 | 51.7% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `151.101.218.13` | 16 | 8.0% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 3 | `100.28.153.226` | 14 | 7.0% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 4 | `2.22.149.153` | 14 | 7.0% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 5 | `3.131.24.55` | 11 | 5.5% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `34.228.104.231` | 11 | 5.5% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 7 | `157.230.12.173` | 11 | 5.5% | Hosting/Cloud (digitalocean) | United States / New Jersey / North Bergen / DigitalOcean, LLC |
| 8 | `18.190.15.50` | 10 | 5.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 9 | `18.221.179.104` | 10 | 5.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
