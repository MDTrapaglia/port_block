# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 746
- Unique source IPs: 606
- Unique countries/cities (24h): 138
- Unique destination ports: 490

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 112 | 15.0% |
| 2 | `5060` | 9 | 1.2% |
| 3 | `22` | 8 | 1.1% |
| 4 | `8080` | 7 | 0.9% |
| 5 | `53` | 7 | 0.9% |
| 6 | `1433` | 6 | 0.8% |
| 7 | `8081` | 6 | 0.8% |
| 8 | `60000` | 5 | 0.7% |
| 9 | `3000` | 5 | 0.7% |
| 10 | `88` | 5 | 0.7% |
| 11 | `64249` | 4 | 0.5% |
| 12 | `21` | 4 | 0.5% |
| 13 | `427` | 4 | 0.5% |
| 14 | `64572` | 4 | 0.5% |
| 15 | `64831` | 4 | 0.5% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 692 | 92.8% |
| 2 | `UDP` | 54 | 7.2% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `2.22.149.146` | 14 | 1.9% |
| 2 | `2.22.149.145` | 11 | 1.5% |
| 3 | `2.22.149.152` | 11 | 1.5% |
| 4 | `70.32.86.195` | 5 | 0.7% |
| 5 | `141.98.83.48` | 4 | 0.5% |
| 6 | `209.38.108.124` | 4 | 0.5% |
| 7 | `103.94.159.10` | 4 | 0.5% |
| 8 | `74.241.240.74` | 3 | 0.4% |
| 9 | `195.184.76.198` | 3 | 0.4% |
| 10 | `35.210.42.150` | 3 | 0.4% |
| 11 | `5.232.126.11` | 3 | 0.4% |
| 12 | `20.39.225.26` | 3 | 0.4% |
| 13 | `3.83.245.221` | 3 | 0.4% |
| 14 | `18.190.15.50` | 3 | 0.4% |
| 15 | `185.73.23.133` | 3 | 0.4% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 647 | 93.5% |
| 2 | `ACK+FIN+PSH` | 30 | 4.3% |
| 3 | `ACK+PSH` | 7 | 1.0% |
| 4 | `SYN+ECE+CWR` | 5 | 0.7% |
| 5 | `ACK+FIN` | 3 | 0.4% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 746 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `70.32.86.195` -> `23` | 5 | 0.7% |
| 2 | `2.22.149.146` -> `64249` | 4 | 0.5% |
| 3 | `2.22.149.145` -> `64572` | 4 | 0.5% |
| 4 | `2.22.149.152` -> `64831` | 4 | 0.5% |
| 5 | `2.22.149.146` -> `64245` | 3 | 0.4% |
| 6 | `2.22.149.146` -> `64246` | 3 | 0.4% |
| 7 | `5.232.126.11` -> `23` | 3 | 0.4% |
| 8 | `141.98.83.48` -> `427` | 3 | 0.4% |
| 9 | `2.180.182.150` -> `23` | 3 | 0.4% |
| 10 | `103.72.87.5` -> `8080` | 3 | 0.4% |
| 11 | `2.22.149.145` -> `64571` | 3 | 0.4% |
| 12 | `109.63.180.83` -> `23` | 3 | 0.4% |
| 13 | `2.22.149.152` -> `64834` | 3 | 0.4% |
| 14 | `175.10.25.124` -> `23` | 2 | 0.3% |
| 15 | `112.103.205.19` -> `23` | 2 | 0.3% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-06 00:00:00:00 | 138 | 18.5% |
| 2026-12-06 01:00:00:00 | 180 | 24.1% |
| 2026-12-06 02:00:00:00 | 189 | 25.3% |
| 2026-12-06 03:00:00:00 | 182 | 24.4% |
| 2026-12-06 04:00:00:00 | 57 | 7.6% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Buenos Aires, Argentina | 36 | 46.8% |
| 2 | Ashburn, United States | 8 | 10.4% |
| 3 | Panama City, Panama | 4 | 5.2% |
| 4 | Amsterdam, The Netherlands | 4 | 5.2% |
| 5 | Kathmandu, Nepal | 4 | 5.2% |
| 6 | Gävle, Sweden | 3 | 3.9% |
| 7 | Warrenton, United States | 3 | 3.9% |
| 8 | Brussels, Belgium | 3 | 3.9% |
| 9 | Mashhad, Iran | 3 | 3.9% |
| 10 | City of London, United Kingdom | 3 | 3.9% |
| 11 | Dublin, United States | 3 | 3.9% |
| 12 | Frankfurt am Main, Germany | 3 | 3.9% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `2.22.149.146` | 14 | 18.2% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 2 | `2.22.149.145` | 11 | 14.3% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 3 | `2.22.149.152` | 11 | 14.3% | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies | CDN/Edge (akamai) |
| 4 | `70.32.86.195` | 5 | 6.5% | United States / Virginia / Ashburn / GoDaddy.com, LLC | No apparent signal |
| 5 | `141.98.83.48` | 4 | 5.2% | Panama / Provincia de Panamá / Panama City / GLOBALHOST | Hosting/Cloud (servers) |
| 6 | `209.38.108.124` | 4 | 5.2% | The Netherlands / North Holland / Amsterdam / DigitalOcean, LLC | Hosting/Cloud (digitalocean) |
| 7 | `103.94.159.10` | 4 | 5.2% | Nepal / Bagmati Province / Kathmandu / Cloud Himalaya Pvt. Ltd | No apparent signal |
| 8 | `74.241.240.74` | 3 | 3.9% | Sweden / Gävleborg County / Gävle / Microsoft Azure Cloud (swedencentral) | Hosting/Cloud (azure) |
| 9 | `195.184.76.198` | 3 | 3.9% | United States / Virginia / Warrenton / ONYPHE | No apparent signal |
| 10 | `35.210.42.150` | 3 | 3.9% | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) | Hosting/Cloud (google cloud) |
| 11 | `5.232.126.11` | 3 | 3.9% | Iran / Razavi Khorasan / Mashhad / Telecommunication Company of Khorasan Razavi | No apparent signal |
| 12 | `20.39.225.26` | 3 | 3.9% | United Kingdom / England / City of London / Microsoft Azure Cloud (uksouth) | Hosting/Cloud (azure) |
| 13 | `3.83.245.221` | 3 | 3.9% | United States / Virginia / Ashburn / AWS EC2 (us-east-1) | Hosting/Cloud (aws) |
| 14 | `18.190.15.50` | 3 | 3.9% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `185.73.23.133` | 3 | 3.9% | Germany / Hesse / Frankfurt am Main / RUB LIR Inet2 | No apparent signal |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `2.22.149.146` | 14 | 23.7% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 2 | `2.22.149.145` | 11 | 18.6% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 3 | `2.22.149.152` | 11 | 18.6% | CDN/Edge (akamai) | Argentina / Buenos Aires F.D. / Buenos Aires / Akamai Technologies |
| 4 | `141.98.83.48` | 4 | 6.8% | Hosting/Cloud (servers) | Panama / Provincia de Panamá / Panama City / GLOBALHOST |
| 5 | `209.38.108.124` | 4 | 6.8% | Hosting/Cloud (digitalocean) | The Netherlands / North Holland / Amsterdam / DigitalOcean, LLC |
| 6 | `74.241.240.74` | 3 | 5.1% | Hosting/Cloud (azure) | Sweden / Gävleborg County / Gävle / Microsoft Azure Cloud (swedencentral) |
| 7 | `35.210.42.150` | 3 | 5.1% | Hosting/Cloud (google cloud) | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) |
| 8 | `20.39.225.26` | 3 | 5.1% | Hosting/Cloud (azure) | United Kingdom / England / City of London / Microsoft Azure Cloud (uksouth) |
| 9 | `3.83.245.221` | 3 | 5.1% | Hosting/Cloud (aws) | United States / Virginia / Ashburn / AWS EC2 (us-east-1) |
| 10 | `18.190.15.50` | 3 | 5.1% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
