# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 590
- Unique source IPs: 499
- Unique countries/cities (24h): 95
- Unique destination ports: 453

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `22` | 14 | 2.4% |
| 2 | `23` | 10 | 1.7% |
| 3 | `3389` | 9 | 1.5% |
| 4 | `8081` | 7 | 1.2% |
| 5 | `8888` | 6 | 1.0% |
| 6 | `8443` | 5 | 0.8% |
| 7 | `1433` | 5 | 0.8% |
| 8 | `5060` | 5 | 0.8% |
| 9 | `8080` | 4 | 0.7% |
| 10 | `3000` | 4 | 0.7% |
| 11 | `5555` | 4 | 0.7% |
| 12 | `21` | 4 | 0.7% |
| 13 | `59278` | 4 | 0.7% |
| 14 | `unknown` | 3 | 0.5% |
| 15 | `500` | 3 | 0.5% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 532 | 90.2% |
| 2 | `UDP` | 55 | 9.3% |
| 3 | `4` | 1 | 0.2% |
| 4 | `132` | 1 | 0.2% |
| 5 | `47` | 1 | 0.2% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23.237.106.194` | 6 | 1.0% |
| 2 | `77.239.124.161` | 6 | 1.0% |
| 3 | `182.92.21.170` | 5 | 0.8% |
| 4 | `23.237.106.198` | 4 | 0.7% |
| 5 | `20.33.63.60` | 4 | 0.7% |
| 6 | `150.107.36.236` | 3 | 0.5% |
| 7 | `141.98.83.48` | 3 | 0.5% |
| 8 | `31.14.32.6` | 3 | 0.5% |
| 9 | `35.206.165.138` | 3 | 0.5% |
| 10 | `66.132.224.43` | 3 | 0.5% |
| 11 | `66.132.224.45` | 2 | 0.3% |
| 12 | `193.163.125.164` | 2 | 0.3% |
| 13 | `66.132.195.30` | 2 | 0.3% |
| 14 | `103.174.238.5` | 2 | 0.3% |
| 15 | `193.163.125.168` | 2 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 532 | 100.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 590 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `20.33.63.60` -> `59278` | 4 | 0.7% |
| 2 | `103.174.238.5` -> `5038` | 2 | 0.3% |
| 3 | `109.63.15.188` -> `22` | 2 | 0.3% |
| 4 | `129.215.199.19` -> `8333` | 2 | 0.3% |
| 5 | `98.81.252.69` -> `8443` | 2 | 0.3% |
| 6 | `149.33.22.121` -> `3000` | 2 | 0.3% |
| 7 | `35.210.80.36` -> `12520` | 2 | 0.3% |
| 8 | `35.206.143.6` -> `5555` | 2 | 0.3% |
| 9 | `119.73.7.202` -> `5555` | 2 | 0.3% |
| 10 | `35.210.83.117` -> `55521` | 2 | 0.3% |
| 11 | `35.206.155.153` -> `1433` | 2 | 0.3% |
| 12 | `79.217.212.41` -> `23` | 2 | 0.3% |
| 13 | `35.206.177.227` -> `15090` | 2 | 0.3% |
| 14 | `66.132.224.45` -> `36719` | 1 | 0.2% |
| 15 | `66.132.159.192` -> `14478` | 1 | 0.2% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-20 00:00:00:00 | 5 | 0.8% |
| 2026-12-20 01:00:00:00 | 180 | 30.5% |
| 2026-12-20 02:00:00:00 | 181 | 30.7% |
| 2026-12-20 03:00:00:00 | 177 | 30.0% |
| 2026-12-20 04:00:00:00 | 47 | 8.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Los Angeles, United States | 13 | 26.0% |
| 2 | Ann Arbor, United States | 7 | 14.0% |
| 3 | Paris, France | 6 | 12.0% |
| 4 | Beijing, China | 5 | 10.0% |
| 5 | São Paulo, Brazil | 4 | 8.0% |
| 6 | Leeds, United Kingdom | 4 | 8.0% |
| 7 | Panama City, Panama | 3 | 6.0% |
| 8 | Amsterdam, The Netherlands | 3 | 6.0% |
| 9 | Brussels, Belgium | 3 | 6.0% |
| 10 | Tangerang, Indonesia | 2 | 4.0% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `23.237.106.194` | 6 | 12.0% | United States / California / Los Angeles / FDCservers.net | Hosting/Cloud (servers) |
| 2 | `77.239.124.161` | 6 | 12.0% | France / Île-de-France / Paris / RocketCloud | No apparent signal |
| 3 | `182.92.21.170` | 5 | 10.0% | China / Beijing / Beijing / Aliyun Computing Co., LTD | Hosting/Cloud (alibaba) |
| 4 | `23.237.106.198` | 4 | 8.0% | United States / California / Los Angeles / FDCservers.net | Hosting/Cloud (servers) |
| 5 | `20.33.63.60` | 4 | 8.0% | Brazil / Sao Paulo / São Paulo / Microsoft Azure Cloud (brazilsouth) | Hosting/Cloud (azure) |
| 6 | `150.107.36.236` | 3 | 6.0% | United States / California / Los Angeles / Ucloud Information Technology (hk) Limited | No apparent signal |
| 7 | `141.98.83.48` | 3 | 6.0% | Panama / Provincia de Panamá / Panama City / GLOBALHOST | Hosting/Cloud (servers) |
| 8 | `31.14.32.6` | 3 | 6.0% | The Netherlands / North Holland / Amsterdam / Modat | No apparent signal |
| 9 | `35.206.165.138` | 3 | 6.0% | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) | Hosting/Cloud (google cloud) |
| 10 | `66.132.224.43` | 3 | 6.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 11 | `66.132.224.45` | 2 | 4.0% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 12 | `193.163.125.164` | 2 | 4.0% | United Kingdom / England / Leeds / Constantine Cybersecurity LTD | No apparent signal |
| 13 | `66.132.195.30` | 2 | 4.0% | United States / Michigan / Ann Arbor / Censys, Inc. | No apparent signal |
| 14 | `103.174.238.5` | 2 | 4.0% | Indonesia / Banten / Tangerang / PT Anugerah Cimanuk Raya | No apparent signal |
| 15 | `193.163.125.168` | 2 | 4.0% | United Kingdom / England / Leeds / Constantine Cybersecurity LTD | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `23.237.106.194` | 6 | 24.0% | Hosting/Cloud (servers) | United States / California / Los Angeles / FDCservers.net |
| 2 | `182.92.21.170` | 5 | 20.0% | Hosting/Cloud (alibaba) | China / Beijing / Beijing / Aliyun Computing Co., LTD |
| 3 | `23.237.106.198` | 4 | 16.0% | Hosting/Cloud (servers) | United States / California / Los Angeles / FDCservers.net |
| 4 | `20.33.63.60` | 4 | 16.0% | Hosting/Cloud (azure) | Brazil / Sao Paulo / São Paulo / Microsoft Azure Cloud (brazilsouth) |
| 5 | `141.98.83.48` | 3 | 12.0% | Hosting/Cloud (servers) | Panama / Provincia de Panamá / Panama City / GLOBALHOST |
| 6 | `35.206.165.138` | 3 | 12.0% | Hosting/Cloud (google cloud) | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
