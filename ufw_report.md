# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 690
- Unique source IPs: 546
- Unique countries/cities (24h): 109
- Unique destination ports: 491

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 15 | 2.2% |
| 2 | `1433` | 9 | 1.3% |
| 3 | `5280` | 8 | 1.2% |
| 4 | `5269` | 7 | 1.0% |
| 5 | `22` | 6 | 0.9% |
| 6 | `8080` | 6 | 0.9% |
| 7 | `5248` | 6 | 0.9% |
| 8 | `8008` | 6 | 0.9% |
| 9 | `3389` | 5 | 0.7% |
| 10 | `53` | 5 | 0.7% |
| 11 | `5249` | 5 | 0.7% |
| 12 | `3000` | 5 | 0.7% |
| 13 | `5431` | 5 | 0.7% |
| 14 | `5060` | 5 | 0.7% |
| 15 | `5446` | 5 | 0.7% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 621 | 90.0% |
| 2 | `UDP` | 68 | 9.9% |
| 3 | `132` | 1 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.58` | 49 | 7.1% |
| 2 | `66.132.224.35` | 6 | 0.9% |
| 3 | `185.242.226.72` | 5 | 0.7% |
| 4 | `141.98.83.48` | 5 | 0.7% |
| 5 | `66.132.224.39` | 5 | 0.7% |
| 6 | `185.73.23.133` | 4 | 0.6% |
| 7 | `66.132.224.46` | 4 | 0.6% |
| 8 | `152.42.218.117` | 4 | 0.6% |
| 9 | `104.238.118.239` | 3 | 0.4% |
| 10 | `66.132.224.41` | 3 | 0.4% |
| 11 | `66.132.224.44` | 3 | 0.4% |
| 12 | `45.198.224.125` | 3 | 0.4% |
| 13 | `35.206.177.227` | 3 | 0.4% |
| 14 | `3.131.24.55` | 3 | 0.4% |
| 15 | `3.15.230.87` | 3 | 0.4% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 618 | 99.5% |
| 2 | `SYN+ECE+CWR` | 3 | 0.5% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 690 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.58` -> `5280` | 8 | 1.2% |
| 2 | `216.180.246.58` -> `5269` | 7 | 1.0% |
| 3 | `216.180.246.58` -> `5248` | 6 | 0.9% |
| 4 | `216.180.246.58` -> `5249` | 5 | 0.7% |
| 5 | `216.180.246.58` -> `5446` | 5 | 0.7% |
| 6 | `216.180.246.58` -> `5353` | 4 | 0.6% |
| 7 | `216.180.246.58` -> `5431` | 4 | 0.6% |
| 8 | `216.180.246.58` -> `5523` | 4 | 0.6% |
| 9 | `104.238.118.239` -> `23` | 3 | 0.4% |
| 10 | `216.180.246.58` -> `5221` | 3 | 0.4% |
| 11 | `216.180.246.58` -> `5242` | 3 | 0.4% |
| 12 | `35.210.84.59` -> `6277` | 3 | 0.4% |
| 13 | `35.206.191.72` -> `3389` | 2 | 0.3% |
| 14 | `35.210.158.208` -> `88` | 2 | 0.3% |
| 15 | `141.98.83.48` -> `11211` | 2 | 0.3% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-13 00:00:00:00 | 104 | 15.1% |
| 2026-12-13 01:00:00:00 | 181 | 26.2% |
| 2026-12-13 02:00:00:00 | 180 | 26.1% |
| 2026-12-13 03:00:00:00 | 180 | 26.1% |
| 2026-12-13 04:00:00:00 | 45 | 6.5% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Massy, France | 49 | 47.6% |
| 2 | Ann Arbor, United States | 21 | 20.4% |
| 3 | Amsterdam, The Netherlands | 5 | 4.9% |
| 4 | Panama City, Panama | 5 | 4.9% |
| 5 | Frankfurt am Main, Germany | 4 | 3.9% |
| 6 | Singapore, Singapore | 4 | 3.9% |
| 7 | Tempe, United States | 3 | 2.9% |
| 8 | Stockholm, Sweden | 3 | 2.9% |
| 9 | Brussels, Belgium | 3 | 2.9% |
| 10 | Dublin, United States | 3 | 2.9% |
| 11 | Columbus, United States | 3 | 2.9% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.58` | 49 | 47.6% | France / Île-de-France / Massy / Internet Utilities NA LLC | Hosting/Cloud (google llc) |
| 2 | `66.132.224.35` | 6 | 5.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 3 | `185.242.226.72` | 5 | 4.9% | The Netherlands / North Holland / Amsterdam / AI Spera | No apparent signal |
| 4 | `141.98.83.48` | 5 | 4.9% | Panama / Provincia de Panamá / Panama City / GLOBALHOST | Hosting/Cloud (servers) |
| 5 | `66.132.224.39` | 5 | 4.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 6 | `185.73.23.133` | 4 | 3.9% | Germany / Hesse / Frankfurt am Main / RUB LIR Inet2 | No apparent signal |
| 7 | `66.132.224.46` | 4 | 3.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 8 | `152.42.218.117` | 4 | 3.9% | Singapore / South West / Singapore / DigitalOcean, LLC | Hosting/Cloud (digitalocean) |
| 9 | `104.238.118.239` | 3 | 2.9% | United States / Arizona / Tempe / GoDaddy.com, LLC | No apparent signal |
| 10 | `66.132.224.41` | 3 | 2.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 11 | `66.132.224.44` | 3 | 2.9% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 12 | `45.198.224.125` | 3 | 2.9% | Sweden / Stockholm County / Stockholm / Vpsvault.host LTD | No apparent signal |
| 13 | `35.206.177.227` | 3 | 2.9% | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) | Hosting/Cloud (google cloud) |
| 14 | `3.131.24.55` | 3 | 2.9% | United States / Ohio / Dublin / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |
| 15 | `3.15.230.87` | 3 | 2.9% | United States / Ohio / Columbus / AWS EC2 (us-east-2) | Hosting/Cloud (aws) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.58` | 49 | 73.1% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Internet Utilities NA LLC |
| 2 | `141.98.83.48` | 5 | 7.5% | Hosting/Cloud (servers) | Panama / Provincia de Panamá / Panama City / GLOBALHOST |
| 3 | `152.42.218.117` | 4 | 6.0% | Hosting/Cloud (digitalocean) | Singapore / South West / Singapore / DigitalOcean, LLC |
| 4 | `35.206.177.227` | 3 | 4.5% | Hosting/Cloud (google cloud) | Belgium / Brussels Capital / Brussels / Google Cloud (europe-west1) |
| 5 | `3.131.24.55` | 3 | 4.5% | Hosting/Cloud (aws) | United States / Ohio / Dublin / AWS EC2 (us-east-2) |
| 6 | `3.15.230.87` | 3 | 4.5% | Hosting/Cloud (aws) | United States / Ohio / Columbus / AWS EC2 (us-east-2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
