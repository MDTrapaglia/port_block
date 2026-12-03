# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4409
- Unique source IPs: 2578
- Unique countries/cities (24h): 415
- Unique destination ports: 2122

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 774 | 17.6% |
| 2 | `22` | 53 | 1.2% |
| 3 | `5060` | 36 | 0.8% |
| 4 | `3389` | 32 | 0.7% |
| 5 | `53` | 28 | 0.6% |
| 6 | `8080` | 23 | 0.5% |
| 7 | `1433` | 20 | 0.5% |
| 8 | `3306` | 19 | 0.4% |
| 9 | `8443` | 16 | 0.4% |
| 10 | `8000` | 16 | 0.4% |
| 11 | `161` | 16 | 0.4% |
| 12 | `3000` | 16 | 0.4% |
| 13 | `21` | 15 | 0.3% |
| 14 | `123` | 14 | 0.3% |
| 15 | `8888` | 14 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4074 | 92.4% |
| 2 | `UDP` | 332 | 7.5% |
| 3 | `132` | 2 | 0.0% |
| 4 | `4` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `209.127.35.186` | 239 | 5.4% |
| 2 | `216.180.246.164` | 86 | 2.0% |
| 3 | `220.249.116.10` | 62 | 1.4% |
| 4 | `151.101.218.13` | 39 | 0.9% |
| 5 | `216.180.246.75` | 24 | 0.5% |
| 6 | `69.55.55.226` | 13 | 0.3% |
| 7 | `149.154.166.110` | 12 | 0.3% |
| 8 | `150.5.135.108` | 12 | 0.3% |
| 9 | `18.190.15.50` | 11 | 0.2% |
| 10 | `85.217.149.27` | 11 | 0.2% |
| 11 | `23.64.58.11` | 11 | 0.2% |
| 12 | `195.184.76.20` | 10 | 0.2% |
| 13 | `18.217.208.51` | 10 | 0.2% |
| 14 | `3.83.245.221` | 10 | 0.2% |
| 15 | `91.196.152.123` | 9 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3957 | 97.1% |
| 2 | `ACK+FIN+PSH` | 78 | 1.9% |
| 3 | `ACK+PSH` | 23 | 0.6% |
| 4 | `ACK+FIN` | 11 | 0.3% |
| 5 | `SYN+ECE+CWR` | 5 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4409 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `150.5.135.108` -> `23` | 12 | 0.3% |
| 2 | `69.206.13.133` -> `7680` | 8 | 0.2% |
| 3 | `216.180.246.164` -> `880` | 8 | 0.2% |
| 4 | `170.51.241.163` -> `50512` | 8 | 0.2% |
| 5 | `149.154.166.110` -> `55102` | 7 | 0.2% |
| 6 | `216.180.246.164` -> `888` | 7 | 0.2% |
| 7 | `216.180.246.164` -> `902` | 7 | 0.2% |
| 8 | `216.180.246.164` -> `1099` | 7 | 0.2% |
| 9 | `113.221.29.209` -> `23` | 6 | 0.1% |
| 10 | `216.180.246.164` -> `900` | 6 | 0.1% |
| 11 | `170.51.247.35` -> `57845` | 6 | 0.1% |
| 12 | `151.101.218.13` -> `57814` | 6 | 0.1% |
| 13 | `151.101.218.13` -> `58119` | 6 | 0.1% |
| 14 | `130.41.68.135` -> `63809` | 5 | 0.1% |
| 15 | `216.180.246.164` -> `853` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-02 04:00:00:00 | 135 | 3.1% |
| 2026-12-02 05:00:00:00 | 192 | 4.4% |
| 2026-12-02 06:00:00:00 | 179 | 4.1% |
| 2026-12-02 07:00:00:00 | 181 | 4.1% |
| 2026-12-02 08:00:00:00 | 179 | 4.1% |
| 2026-12-02 09:00:00:00 | 180 | 4.1% |
| 2026-12-02 10:00:00:00 | 192 | 4.4% |
| 2026-12-02 11:00:00:00 | 180 | 4.1% |
| 2026-12-02 12:00:00:00 | 180 | 4.1% |
| 2026-12-02 13:00:00:00 | 179 | 4.1% |
| 2026-12-02 14:00:00:00 | 180 | 4.1% |
| 2026-12-02 15:00:00:00 | 180 | 4.1% |
| 2026-12-02 16:00:00:00 | 181 | 4.1% |
| 2026-12-02 17:00:00:00 | 200 | 4.5% |
| 2026-12-02 18:00:00:00 | 180 | 4.1% |
| 2026-12-02 19:00:00:00 | 180 | 4.1% |
| 2026-12-02 20:00:00:00 | 194 | 4.4% |
| 2026-12-02 21:00:00:00 | 179 | 4.1% |
| 2026-12-02 22:00:00:00 | 180 | 4.1% |
| 2026-12-02 23:00:00:00 | 189 | 4.3% |
| 2026-12-03 00:00:00:00 | 197 | 4.5% |
| 2026-12-03 01:00:00:00 | 179 | 4.1% |
| 2026-12-03 02:00:00:00 | 181 | 4.1% |
| 2026-12-03 03:00:00:00 | 187 | 4.2% |
| 2026-12-03 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Vancouver, Canada | 239 | 42.8% |
| 2 | Massy, France | 110 | 19.7% |
| 3 | Wuhan, China | 62 | 11.1% |
| 4 | Buenos Aires, Argentina | 50 | 8.9% |
| 5 | Dublin, United States | 21 | 3.8% |
| 6 | North Bergen, United States | 13 | 2.3% |
| 7 | Amsterdam, Netherlands | 12 | 2.1% |
| 8 | Hong Kong, Hong Kong | 12 | 2.1% |
| 9 | Beauharnois, Canada | 11 | 2.0% |
| 10 | Warrenton, United States | 10 | 1.8% |
| 11 | Ashburn, United States | 10 | 1.8% |
| 12 | Roubaix, France | 9 | 1.6% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `209.127.35.186` | 239 | 42.8% | Canada / British Columbia / Vancouver / ServerMania Inc | No apparent signal |
| 2 | `216.180.246.164` | 86 | 15.4% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |
| 3 | `220.249.116.10` | 62 | 11.1% | China / Hubei / Wuhan / CNC Group CHINA169 Hubei Province Network | No apparent signal |
| 4 | `151.101.218.13` | 39 | 7.0% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |
| 5 | `216.180.246.75` | 24 | 4.3% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 6 | `69.55.55.226` | 13 | 2.3% | United States / New Jersey / North Bergen / Digital Ocean | Hosting/Cloud (digitalocean) |
| 7 | `149.154.166.110` | 12 | 2.1% | Netherlands / North Holland / Amsterdam / Telegram Messenger Amsterdam Network | No apparent signal |
| 8 | `150.5.135.108` | 12 | 2.1% | Hong Kong / Kowloon / Hong Kong / Byteplus Pte. Ltd | No apparent signal |
| 9 | `18.190.15.50` | 11 | 2.0% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 10 | `85.217.149.27` | 11 | 2.0% | Canada / Quebec / Beauharnois / Modat B.V | No apparent signal |
| 11 | `23.64.58.11` | 11 | 2.0% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. | CDN/Edge (akamai) |
| 12 | `195.184.76.20` | 10 | 1.8% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 13 | `18.217.208.51` | 10 | 1.8% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 14 | `3.83.245.221` | 10 | 1.8% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 15 | `91.196.152.123` | 9 | 1.6% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.164` | 86 | 42.2% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |
| 2 | `151.101.218.13` | 39 | 19.1% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |
| 3 | `216.180.246.75` | 24 | 11.8% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 4 | `69.55.55.226` | 13 | 6.4% | Hosting/Cloud (digitalocean) | United States / New Jersey / North Bergen / Digital Ocean |
| 5 | `18.190.15.50` | 11 | 5.4% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `23.64.58.11` | 11 | 5.4% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies, Inc. |
| 7 | `18.217.208.51` | 10 | 4.9% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 8 | `3.83.245.221` | 10 | 4.9% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
