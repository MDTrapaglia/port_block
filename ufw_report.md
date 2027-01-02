# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4426
- Unique source IPs: 2845
- Unique countries/cities (24h): 255
- Unique destination ports: 2483

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 86 | 1.9% |
| 2 | `22` | 69 | 1.6% |
| 3 | `8080` | 52 | 1.2% |
| 4 | `3389` | 31 | 0.7% |
| 5 | `5060` | 29 | 0.7% |
| 6 | `8000` | 28 | 0.6% |
| 7 | `8443` | 28 | 0.6% |
| 8 | `53` | 27 | 0.6% |
| 9 | `8888` | 24 | 0.5% |
| 10 | `1433` | 23 | 0.5% |
| 11 | `3306` | 21 | 0.5% |
| 12 | `27017` | 19 | 0.4% |
| 13 | `3000` | 18 | 0.4% |
| 14 | `5432` | 18 | 0.4% |
| 15 | `2222` | 18 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4046 | 91.4% |
| 2 | `UDP` | 368 | 8.3% |
| 3 | `132` | 9 | 0.2% |
| 4 | `47` | 2 | 0.0% |
| 5 | `4` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `48.102.228.150` | 57 | 1.3% |
| 2 | `62.210.142.162` | 33 | 0.7% |
| 3 | `216.180.246.127` | 23 | 0.5% |
| 4 | `91.92.47.16` | 20 | 0.5% |
| 5 | `137.184.79.235` | 15 | 0.3% |
| 6 | `141.98.83.48` | 13 | 0.3% |
| 7 | `85.217.140.18` | 12 | 0.3% |
| 8 | `180.93.245.203` | 12 | 0.3% |
| 9 | `2.23.164.180` | 12 | 0.3% |
| 10 | `149.154.166.110` | 12 | 0.3% |
| 11 | `85.217.140.30` | 11 | 0.2% |
| 12 | `85.217.140.22` | 11 | 0.2% |
| 13 | `104.234.112.250` | 11 | 0.2% |
| 14 | `18.190.15.50` | 11 | 0.2% |
| 15 | `3.15.230.87` | 11 | 0.2% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3901 | 96.4% |
| 2 | `ACK+FIN+PSH` | 89 | 2.2% |
| 3 | `ACK+PSH` | 31 | 0.8% |
| 4 | `ACK+FIN` | 15 | 0.4% |
| 5 | `SYN+ECE+CWR` | 9 | 0.2% |
| 6 | `ACK` | 1 | 0.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4426 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.127` -> `7649` | 11 | 0.2% |
| 2 | `2.23.164.167` -> `54785` | 8 | 0.2% |
| 3 | `202.112.237.201` -> `53` | 8 | 0.2% |
| 4 | `2.23.164.180` -> `54779` | 7 | 0.2% |
| 5 | `216.180.246.127` -> `7443` | 7 | 0.2% |
| 6 | `216.180.246.236` -> `23000` | 6 | 0.1% |
| 7 | `62.210.142.162` -> `28080` | 6 | 0.1% |
| 8 | `62.210.142.162` -> `29656` | 6 | 0.1% |
| 9 | `139.162.10.58` -> `8888` | 5 | 0.1% |
| 10 | `151.243.11.230` -> `53` | 5 | 0.1% |
| 11 | `151.101.3.10` -> `53910` | 5 | 0.1% |
| 12 | `66.132.224.244` -> `554` | 5 | 0.1% |
| 13 | `2.23.164.180` -> `54718` | 5 | 0.1% |
| 14 | `2.23.164.182` -> `55641` | 5 | 0.1% |
| 15 | `149.154.166.110` -> `35706` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2027-01-01 04:00:00:00 | 136 | 3.1% |
| 2027-01-01 05:00:00:00 | 179 | 4.0% |
| 2027-01-01 06:00:00:00 | 181 | 4.1% |
| 2027-01-01 07:00:00:00 | 180 | 4.1% |
| 2027-01-01 08:00:00:00 | 180 | 4.1% |
| 2027-01-01 09:00:00:00 | 180 | 4.1% |
| 2027-01-01 10:00:00:00 | 180 | 4.1% |
| 2027-01-01 11:00:00:00 | 185 | 4.2% |
| 2027-01-01 12:00:00:00 | 183 | 4.1% |
| 2027-01-01 13:00:00:00 | 205 | 4.6% |
| 2027-01-01 14:00:00:00 | 180 | 4.1% |
| 2027-01-01 15:00:00:00 | 187 | 4.2% |
| 2027-01-01 16:00:00:00 | 185 | 4.2% |
| 2027-01-01 17:00:00:00 | 178 | 4.0% |
| 2027-01-01 18:00:00:00 | 181 | 4.1% |
| 2027-01-01 19:00:00:00 | 186 | 4.2% |
| 2027-01-01 20:00:00:00 | 179 | 4.0% |
| 2027-01-01 21:00:00:00 | 193 | 4.4% |
| 2027-01-01 22:00:00:00 | 193 | 4.4% |
| 2027-01-01 23:00:00:00 | 185 | 4.2% |
| 2027-01-02 00:00:00:00 | 187 | 4.2% |
| 2027-01-02 01:00:00:00 | 189 | 4.3% |
| 2027-01-02 02:00:00:00 | 180 | 4.1% |
| 2027-01-02 03:00:00:00 | 188 | 4.2% |
| 2027-01-02 04:00:00:00 | 45 | 1.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Eschborn, Germany | 57 | 21.6% |
| 2 | Gravelines, France | 34 | 12.9% |
| 3 | Paris, France | 33 | 12.5% |
| 4 | Massy, France | 23 | 8.7% |
| 5 | Amsterdam, The Netherlands | 20 | 7.6% |
| 6 | North Bergen, United States | 15 | 5.7% |
| 7 | Panama City, Panama | 13 | 4.9% |
| 8 | Quận Bốn, Vietnam | 12 | 4.5% |
| 9 | Buenos Aires, Argentina | 12 | 4.5% |
| 10 | Amsterdam, Netherlands | 12 | 4.5% |
| 11 | São Paulo, Brazil | 11 | 4.2% |
| 12 | Dublin, United States | 11 | 4.2% |
| 13 | Columbus, United States | 11 | 4.2% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `48.102.228.150` | 57 | 21.6% | Germany / Hesse / Eschborn / Xorek.Cloud Frankfurt | No apparent signal |
| 2 | `62.210.142.162` | 33 | 12.5% | France / Île-de-France / Paris / ONLINE | Hosting/Cloud (scaleway) |
| 3 | `216.180.246.127` | 23 | 8.7% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |
| 4 | `91.92.47.16` | 20 | 7.6% | The Netherlands / North Holland / Amsterdam / TechTies Inc | No apparent signal |
| 5 | `137.184.79.235` | 15 | 5.7% | United States / New Jersey / North Bergen / Digital Ocean | Hosting/Cloud (digitalocean) |
| 6 | `141.98.83.48` | 13 | 4.9% | Panama / Provincia de Panamá / Panama City / GLOBALHOST | Hosting/Cloud (servers) |
| 7 | `85.217.140.18` | 12 | 4.5% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 8 | `180.93.245.203` | 12 | 4.5% | Vietnam / Ho Chi Minh City (HCMC) / Quận Bốn / Saigon Postel Corporation | No apparent signal |
| 9 | `2.23.164.180` | 12 | 4.5% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 10 | `149.154.166.110` | 12 | 4.5% | Netherlands / North Holland / Amsterdam / Telegram Messenger Amsterdam Network | No apparent signal |
| 11 | `85.217.140.30` | 11 | 4.2% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 12 | `85.217.140.22` | 11 | 4.2% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 13 | `104.234.112.250` | 11 | 4.2% | Brazil / São Paulo / São Paulo / EMBNEX, LLC | No apparent signal |
| 14 | `18.190.15.50` | 11 | 4.2% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `3.15.230.87` | 11 | 4.2% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `62.210.142.162` | 33 | 28.0% | Hosting/Cloud (scaleway) | France / Île-de-France / Paris / ONLINE |
| 2 | `216.180.246.127` | 23 | 19.5% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |
| 3 | `137.184.79.235` | 15 | 12.7% | Hosting/Cloud (digitalocean) | United States / New Jersey / North Bergen / Digital Ocean |
| 4 | `141.98.83.48` | 13 | 11.0% | Hosting/Cloud (servers) | Panama / Provincia de Panamá / Panama City / GLOBALHOST |
| 5 | `2.23.164.180` | 12 | 10.2% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 6 | `18.190.15.50` | 11 | 9.3% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 7 | `3.15.230.87` | 11 | 9.3% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
