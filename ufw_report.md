# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4373
- Unique source IPs: 2526
- Unique countries/cities (24h): 290
- Unique destination ports: 2389

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 99 | 2.3% |
| 2 | `22` | 88 | 2.0% |
| 3 | `3389` | 53 | 1.2% |
| 4 | `1433` | 40 | 0.9% |
| 5 | `53` | 36 | 0.8% |
| 6 | `5060` | 30 | 0.7% |
| 7 | `8080` | 29 | 0.7% |
| 8 | `3306` | 22 | 0.5% |
| 9 | `8000` | 19 | 0.4% |
| 10 | `8443` | 19 | 0.4% |
| 11 | `3000` | 19 | 0.4% |
| 12 | `123` | 18 | 0.4% |
| 13 | `21` | 16 | 0.4% |
| 14 | `8081` | 16 | 0.4% |
| 15 | `8888` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3987 | 91.2% |
| 2 | `UDP` | 377 | 8.6% |
| 3 | `47` | 5 | 0.1% |
| 4 | `132` | 4 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.83` | 172 | 3.9% |
| 2 | `45.198.224.125` | 17 | 0.4% |
| 3 | `151.101.218.13` | 15 | 0.3% |
| 4 | `66.132.224.38` | 14 | 0.3% |
| 5 | `66.132.224.31` | 14 | 0.3% |
| 6 | `192.207.105.196` | 13 | 0.3% |
| 7 | `66.132.224.39` | 13 | 0.3% |
| 8 | `66.132.224.36` | 12 | 0.3% |
| 9 | `18.217.208.51` | 12 | 0.3% |
| 10 | `18.221.179.104` | 12 | 0.3% |
| 11 | `100.28.153.226` | 12 | 0.3% |
| 12 | `85.217.140.27` | 12 | 0.3% |
| 13 | `96.17.164.227` | 12 | 0.3% |
| 14 | `66.132.224.43` | 11 | 0.3% |
| 15 | `66.132.224.45` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3903 | 97.9% |
| 2 | `ACK+FIN+PSH` | 46 | 1.2% |
| 3 | `SYN+ECE+CWR` | 15 | 0.4% |
| 4 | `ACK+PSH` | 12 | 0.3% |
| 5 | `ACK+FIN` | 7 | 0.2% |
| 6 | `ACK` | 4 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4373 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.83` -> `6610` | 10 | 0.2% |
| 2 | `216.180.246.83` -> `6697` | 9 | 0.2% |
| 3 | `167.82.86.13` -> `53592` | 9 | 0.2% |
| 4 | `216.180.246.83` -> `6306` | 8 | 0.2% |
| 5 | `216.180.246.83` -> `6464` | 8 | 0.2% |
| 6 | `216.180.246.83` -> `5910` | 7 | 0.2% |
| 7 | `216.180.246.83` -> `6400` | 7 | 0.2% |
| 8 | `216.180.246.83` -> `6401` | 7 | 0.2% |
| 9 | `216.180.246.83` -> `6467` | 7 | 0.2% |
| 10 | `216.180.246.83` -> `6677` | 7 | 0.2% |
| 11 | `151.101.218.13` -> `52759` | 7 | 0.2% |
| 12 | `151.243.11.230` -> `53` | 6 | 0.1% |
| 13 | `216.180.246.83` -> `5568` | 6 | 0.1% |
| 14 | `216.180.246.83` -> `5810` | 6 | 0.1% |
| 15 | `216.180.246.83` -> `6023` | 6 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-13 04:00:00:00 | 133 | 3.0% |
| 2026-12-13 05:00:00:00 | 182 | 4.2% |
| 2026-12-13 06:00:00:00 | 180 | 4.1% |
| 2026-12-13 07:00:00:00 | 180 | 4.1% |
| 2026-12-13 08:00:00:00 | 179 | 4.1% |
| 2026-12-13 09:00:00:00 | 180 | 4.1% |
| 2026-12-13 10:00:00:00 | 176 | 4.0% |
| 2026-12-13 11:00:00:00 | 183 | 4.2% |
| 2026-12-13 12:00:00:00 | 188 | 4.3% |
| 2026-12-13 13:00:00:00 | 190 | 4.3% |
| 2026-12-13 14:00:00:00 | 178 | 4.1% |
| 2026-12-13 15:00:00:00 | 182 | 4.2% |
| 2026-12-13 16:00:00:00 | 179 | 4.1% |
| 2026-12-13 17:00:00:00 | 177 | 4.0% |
| 2026-12-13 18:00:00:00 | 183 | 4.2% |
| 2026-12-13 19:00:00:00 | 181 | 4.1% |
| 2026-12-13 20:00:00:00 | 179 | 4.1% |
| 2026-12-13 21:00:00:00 | 181 | 4.1% |
| 2026-12-13 22:00:00:00 | 205 | 4.7% |
| 2026-12-13 23:00:00:00 | 190 | 4.3% |
| 2026-12-14 00:00:00:00 | 181 | 4.1% |
| 2026-12-14 01:00:00:00 | 181 | 4.1% |
| 2026-12-14 02:00:00:00 | 179 | 4.1% |
| 2026-12-14 03:00:00:00 | 181 | 4.1% |
| 2026-12-14 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 172 | 48.9% |
| 2 | Ann Arbor, United States | 75 | 21.3% |
| 3 | Buenos Aires, Argentina | 27 | 7.7% |
| 4 | Dublin, United States | 24 | 6.8% |
| 5 | Stockholm, Sweden | 17 | 4.8% |
| 6 | Newburyport, United States | 13 | 3.7% |
| 7 | Ashburn, United States | 12 | 3.4% |
| 8 | Gravelines, France | 12 | 3.4% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.83` | 172 | 48.9% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `45.198.224.125` | 17 | 4.8% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 3 | `151.101.218.13` | 15 | 4.3% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 4 | `66.132.224.38` | 14 | 4.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 5 | `66.132.224.31` | 14 | 4.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 6 | `192.207.105.196` | 13 | 3.7% | United States / Massachusetts / Newburyport / Searchlight Cyber LLC | Hosting/Cloud (ovh) |
| 7 | `66.132.224.39` | 13 | 3.7% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 8 | `66.132.224.36` | 12 | 3.4% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 9 | `18.217.208.51` | 12 | 3.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `18.221.179.104` | 12 | 3.4% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 11 | `100.28.153.226` | 12 | 3.4% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 12 | `85.217.140.27` | 12 | 3.4% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 13 | `96.17.164.227` | 12 | 3.4% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. | CDN/Edge (akamai) |
| 14 | `66.132.224.43` | 11 | 3.1% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 15 | `66.132.224.45` | 11 | 3.1% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.83` | 172 | 69.4% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `151.101.218.13` | 15 | 6.0% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 3 | `192.207.105.196` | 13 | 5.2% | Hosting/Cloud (ovh) | United States / Massachusetts / Newburyport / Searchlight Cyber LLC |
| 4 | `18.217.208.51` | 12 | 4.8% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 5 | `18.221.179.104` | 12 | 4.8% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `100.28.153.226` | 12 | 4.8% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 7 | `96.17.164.227` | 12 | 4.8% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
