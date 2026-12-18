# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4364
- Unique source IPs: 2572
- Unique countries/cities (24h): 249
- Unique destination ports: 2547

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 122 | 2.8% |
| 2 | `22` | 63 | 1.4% |
| 3 | `1433` | 42 | 1.0% |
| 4 | `53` | 36 | 0.8% |
| 5 | `8080` | 35 | 0.8% |
| 6 | `3389` | 34 | 0.8% |
| 7 | `5060` | 29 | 0.7% |
| 8 | `444` | 25 | 0.6% |
| 9 | `2222` | 18 | 0.4% |
| 10 | `161` | 18 | 0.4% |
| 11 | `9200` | 16 | 0.4% |
| 12 | `3306` | 15 | 0.3% |
| 13 | `2323` | 14 | 0.3% |
| 14 | `8443` | 14 | 0.3% |
| 15 | `1723` | 13 | 0.3% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3984 | 91.3% |
| 2 | `UDP` | 371 | 8.5% |
| 3 | `132` | 5 | 0.1% |
| 4 | `47` | 3 | 0.1% |
| 5 | `41` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `147.135.213.30` | 49 | 1.1% |
| 2 | `102.220.161.84` | 47 | 1.1% |
| 3 | `108.190.175.8` | 37 | 0.8% |
| 4 | `192.207.105.196` | 34 | 0.8% |
| 5 | `66.132.224.41` | 15 | 0.3% |
| 6 | `165.227.198.74` | 15 | 0.3% |
| 7 | `66.132.224.36` | 13 | 0.3% |
| 8 | `185.121.139.148` | 13 | 0.3% |
| 9 | `66.132.224.42` | 12 | 0.3% |
| 10 | `91.196.152.123` | 12 | 0.3% |
| 11 | `85.217.140.6` | 12 | 0.3% |
| 12 | `66.132.224.33` | 12 | 0.3% |
| 13 | `66.132.224.35` | 12 | 0.3% |
| 14 | `3.147.122.184` | 11 | 0.3% |
| 15 | `195.184.76.175` | 11 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3911 | 98.2% |
| 2 | `ACK+FIN+PSH` | 42 | 1.1% |
| 3 | `ACK+PSH` | 17 | 0.4% |
| 4 | `SYN+ECE+CWR` | 12 | 0.3% |
| 5 | `ACK+FIN` | 2 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4364 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `108.190.175.8` -> `23` | 32 | 0.7% |
| 2 | `192.207.105.196` -> `444` | 21 | 0.5% |
| 3 | `78.84.151.172` -> `23` | 9 | 0.2% |
| 4 | `151.101.218.13` -> `50679` | 8 | 0.2% |
| 5 | `104.238.118.239` -> `23` | 7 | 0.2% |
| 6 | `186.123.1.125` -> `1433` | 6 | 0.1% |
| 7 | `45.198.224.251` -> `53` | 6 | 0.1% |
| 8 | `216.180.246.178` -> `8080` | 6 | 0.1% |
| 9 | `192.207.105.196` -> `10443` | 6 | 0.1% |
| 10 | `95.100.88.49` -> `50719` | 6 | 0.1% |
| 11 | `178.20.210.152` -> `1723` | 5 | 0.1% |
| 12 | `103.174.238.5` -> `5038` | 5 | 0.1% |
| 13 | `108.190.175.8` -> `2323` | 5 | 0.1% |
| 14 | `185.223.235.8` -> `29900` | 5 | 0.1% |
| 15 | `57.144.206.196` -> `58434` | 5 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-17 04:00:00:00 | 134 | 3.1% |
| 2026-12-17 05:00:00:00 | 179 | 4.1% |
| 2026-12-17 06:00:00:00 | 181 | 4.1% |
| 2026-12-17 07:00:00:00 | 180 | 4.1% |
| 2026-12-17 08:00:00:00 | 180 | 4.1% |
| 2026-12-17 09:00:00:00 | 180 | 4.1% |
| 2026-12-17 10:00:00:00 | 180 | 4.1% |
| 2026-12-17 11:00:00:00 | 179 | 4.1% |
| 2026-12-17 12:00:00:00 | 181 | 4.1% |
| 2026-12-17 13:00:00:00 | 180 | 4.1% |
| 2026-12-17 14:00:00:00 | 181 | 4.1% |
| 2026-12-17 15:00:00:00 | 179 | 4.1% |
| 2026-12-17 16:00:00:00 | 180 | 4.1% |
| 2026-12-17 17:00:00:00 | 180 | 4.1% |
| 2026-12-17 18:00:00:00 | 180 | 4.1% |
| 2026-12-17 19:00:00:00 | 180 | 4.1% |
| 2026-12-17 20:00:00:00 | 178 | 4.1% |
| 2026-12-17 21:00:00:00 | 181 | 4.1% |
| 2026-12-17 22:00:00:00 | 181 | 4.1% |
| 2026-12-17 23:00:00:00 | 181 | 4.1% |
| 2026-12-18 00:00:00:00 | 179 | 4.1% |
| 2026-12-18 01:00:00:00 | 190 | 4.4% |
| 2026-12-18 02:00:00:00 | 214 | 4.9% |
| 2026-12-18 03:00:00:00 | 180 | 4.1% |
| 2026-12-18 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Ann Arbor, United States | 64 | 21.0% |
| 2 | Roubaix, France | 61 | 20.0% |
| 3 | Ljubljana, Slovenia | 47 | 15.4% |
| 4 | Auburndale, United States | 37 | 12.1% |
| 5 | Newburyport, United States | 34 | 11.1% |
| 6 | North Bergen, United States | 15 | 4.9% |
| 7 | City of London, United Kingdom | 13 | 4.3% |
| 8 | Gravelines, France | 12 | 3.9% |
| 9 | Dublin, United States | 11 | 3.6% |
| 10 | Warrenton, United States | 11 | 3.6% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `147.135.213.30` | 49 | 16.1% | France / Hauts-de-France / Roubaix / OVH | Hosting/Cloud (ovh) |
| 2 | `102.220.161.84` | 47 | 15.4% | Slovenia / Ljubljana / Ljubljana / VPS Dedicated LLC | No apparent signal |
| 3 | `108.190.175.8` | 37 | 12.1% | United States / Florida / Auburndale / Spectrum | No apparent signal |
| 4 | `192.207.105.196` | 34 | 11.1% | United States / Massachusetts / Newburyport / Searchlight Cyber LLC | Hosting/Cloud (ovh) |
| 5 | `66.132.224.41` | 15 | 4.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 6 | `165.227.198.74` | 15 | 4.9% | United States / New Jersey / North Bergen / DigitalOcean, LLC | Hosting/Cloud (digitalocean) |
| 7 | `66.132.224.36` | 13 | 4.3% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 8 | `185.121.139.148` | 13 | 4.3% | United Kingdom / England / City of London / Hydra Communications Ltd | No apparent signal |
| 9 | `66.132.224.42` | 12 | 3.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 10 | `91.196.152.123` | 12 | 3.9% | France / Hauts-de-France / Roubaix / ONYPHE | No apparent signal |
| 11 | `85.217.140.6` | 12 | 3.9% | France / Hauts-de-France / Gravelines / Modat B.V | No apparent signal |
| 12 | `66.132.224.33` | 12 | 3.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 13 | `66.132.224.35` | 12 | 3.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 14 | `3.147.122.184` | 11 | 3.6% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `195.184.76.175` | 11 | 3.6% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `147.135.213.30` | 49 | 45.0% | Hosting/Cloud (ovh) | France / Hauts-de-France / Roubaix / OVH |
| 2 | `192.207.105.196` | 34 | 31.2% | Hosting/Cloud (ovh) | United States / Massachusetts / Newburyport / Searchlight Cyber LLC |
| 3 | `165.227.198.74` | 15 | 13.8% | Hosting/Cloud (digitalocean) | United States / New Jersey / North Bergen / DigitalOcean, LLC |
| 4 | `3.147.122.184` | 11 | 10.1% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
