# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4404
- Unique source IPs: 2530
- Unique countries/cities (24h): 281
- Unique destination ports: 2296

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 102 | 2.3% |
| 2 | `1433` | 59 | 1.3% |
| 3 | `22` | 58 | 1.3% |
| 4 | `53` | 43 | 1.0% |
| 5 | `8080` | 36 | 0.8% |
| 6 | `3389` | 36 | 0.8% |
| 7 | `5060` | 29 | 0.7% |
| 8 | `3306` | 26 | 0.6% |
| 9 | `8081` | 25 | 0.6% |
| 10 | `60000` | 24 | 0.5% |
| 11 | `8888` | 20 | 0.5% |
| 12 | `9200` | 19 | 0.4% |
| 13 | `8443` | 18 | 0.4% |
| 14 | `3000` | 18 | 0.4% |
| 15 | `8000` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4009 | 91.0% |
| 2 | `UDP` | 387 | 8.8% |
| 3 | `47` | 4 | 0.1% |
| 4 | `132` | 3 | 0.1% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.150` | 173 | 3.9% |
| 2 | `23.237.106.198` | 37 | 0.8% |
| 3 | `74.82.62.137` | 32 | 0.7% |
| 4 | `183.91.11.226` | 22 | 0.5% |
| 5 | `23.237.106.194` | 20 | 0.5% |
| 6 | `45.198.224.125` | 17 | 0.4% |
| 7 | `151.101.218.13` | 16 | 0.4% |
| 8 | `18.119.209.50` | 15 | 0.3% |
| 9 | `66.132.224.31` | 15 | 0.3% |
| 10 | `216.180.246.216` | 15 | 0.3% |
| 11 | `66.132.224.37` | 14 | 0.3% |
| 12 | `204.8.237.127` | 14 | 0.3% |
| 13 | `151.101.218.73` | 14 | 0.3% |
| 14 | `3.83.245.221` | 13 | 0.3% |
| 15 | `66.132.224.45` | 12 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3898 | 97.2% |
| 2 | `ACK+FIN+PSH` | 60 | 1.5% |
| 3 | `SYN+ECE+CWR` | 15 | 0.4% |
| 4 | `ACK+PSH` | 13 | 0.3% |
| 5 | `ACK+FIN` | 11 | 0.3% |
| 6 | `ACK+RST` | 10 | 0.2% |
| 7 | `ACK` | 1 | 0.0% |
| 8 | `RST` | 1 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4404 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `183.91.11.226` -> `23` | 22 | 0.5% |
| 2 | `216.180.246.216` -> `60000` | 10 | 0.2% |
| 3 | `45.198.224.125` -> `8081` | 8 | 0.2% |
| 4 | `216.180.246.150` -> `8789` | 8 | 0.2% |
| 5 | `216.180.246.150` -> `8881` | 8 | 0.2% |
| 6 | `216.180.246.150` -> `8898` | 8 | 0.2% |
| 7 | `216.180.246.150` -> `8920` | 8 | 0.2% |
| 8 | `216.180.246.150` -> `8993` | 8 | 0.2% |
| 9 | `216.180.246.150` -> `8994` | 8 | 0.2% |
| 10 | `216.180.246.150` -> `9056` | 8 | 0.2% |
| 11 | `151.101.218.73` -> `52559` | 7 | 0.2% |
| 12 | `216.180.246.150` -> `8784` | 7 | 0.2% |
| 13 | `216.180.246.150` -> `8853` | 7 | 0.2% |
| 14 | `216.180.246.150` -> `8933` | 7 | 0.2% |
| 15 | `185.223.235.54` -> `29900` | 7 | 0.2% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-20 04:00:00:00 | 135 | 3.1% |
| 2026-12-20 05:00:00:00 | 179 | 4.1% |
| 2026-12-20 06:00:00:00 | 197 | 4.5% |
| 2026-12-20 07:00:00:00 | 188 | 4.3% |
| 2026-12-20 08:00:00:00 | 182 | 4.1% |
| 2026-12-20 09:00:00:00 | 180 | 4.1% |
| 2026-12-20 10:00:00:00 | 180 | 4.1% |
| 2026-12-20 11:00:00:00 | 180 | 4.1% |
| 2026-12-20 12:00:00:00 | 180 | 4.1% |
| 2026-12-20 13:00:00:00 | 180 | 4.1% |
| 2026-12-20 14:00:00:00 | 178 | 4.0% |
| 2026-12-20 15:00:00:00 | 182 | 4.1% |
| 2026-12-20 16:00:00:00 | 190 | 4.3% |
| 2026-12-20 17:00:00:00 | 181 | 4.1% |
| 2026-12-20 18:00:00:00 | 179 | 4.1% |
| 2026-12-20 19:00:00:00 | 180 | 4.1% |
| 2026-12-20 20:00:00:00 | 180 | 4.1% |
| 2026-12-20 21:00:00:00 | 180 | 4.1% |
| 2026-12-20 22:00:00:00 | 180 | 4.1% |
| 2026-12-20 23:00:00:00 | 186 | 4.2% |
| 2026-12-21 00:00:00:00 | 219 | 5.0% |
| 2026-12-21 01:00:00:00 | 181 | 4.1% |
| 2026-12-21 02:00:00:00 | 179 | 4.1% |
| 2026-12-21 03:00:00:00 | 182 | 4.1% |
| 2026-12-21 04:00:00:00 | 46 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 188 | 43.8% |
| 2 | Los Angeles, United States | 57 | 13.3% |
| 3 | Ann Arbor, United States | 41 | 9.6% |
| 4 | Napa, United States | 32 | 7.5% |
| 5 | Hanoi, Vietnam | 22 | 5.1% |
| 6 | Stockholm, Sweden | 17 | 4.0% |
| 7 | Buenos Aires, Argentina | 16 | 3.7% |
| 8 | Dublin, United States | 15 | 3.5% |
| 9 | Piscataway, United States | 14 | 3.3% |
| 10 | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | 14 | 3.3% |
| 11 | Ashburn, United States | 13 | 3.0% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.150` | 173 | 40.3% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `23.237.106.198` | 37 | 8.6% | United States / California / Los Angeles / FDCservers.net | Hosting/Cloud (servers) |
| 3 | `74.82.62.137` | 32 | 7.5% | United States / California / Napa / Online Brand Builder, LLC | No apparent signal |
| 4 | `183.91.11.226` | 22 | 5.1% | Vietnam / Hanoi / Hanoi / CMCTELECOM | No apparent signal |
| 5 | `23.237.106.194` | 20 | 4.7% | United States / California / Los Angeles / FDCservers.net | Hosting/Cloud (servers) |
| 6 | `45.198.224.125` | 17 | 4.0% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 7 | `151.101.218.13` | 16 | 3.7% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 8 | `18.119.209.50` | 15 | 3.5% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 9 | `66.132.224.31` | 15 | 3.5% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `216.180.246.216` | 15 | 3.5% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 11 | `66.132.224.37` | 14 | 3.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 12 | `204.8.237.127` | 14 | 3.3% | United States / New Jersey / Piscataway / HYAS | No apparent signal |
| 13 | `151.101.218.73` | 14 | 3.3% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 14 | `3.83.245.221` | 13 | 3.0% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 15 | `66.132.224.45` | 12 | 2.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.150` | 173 | 57.1% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `23.237.106.198` | 37 | 12.2% | Hosting/Cloud (servers) | United States / California / Los Angeles / FDCservers.net |
| 3 | `23.237.106.194` | 20 | 6.6% | Hosting/Cloud (servers) | United States / California / Los Angeles / FDCservers.net |
| 4 | `151.101.218.13` | 16 | 5.3% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 5 | `18.119.209.50` | 15 | 5.0% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `216.180.246.216` | 15 | 5.0% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 7 | `151.101.218.73` | 14 | 4.6% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 8 | `3.83.245.221` | 13 | 4.3% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
