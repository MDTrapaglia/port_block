# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4379
- Unique source IPs: 2463
- Unique countries/cities (24h): 361
- Unique destination ports: 2288

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 459 | 10.5% |
| 2 | `22` | 59 | 1.3% |
| 3 | `34567` | 46 | 1.1% |
| 4 | `8080` | 39 | 0.9% |
| 5 | `5060` | 30 | 0.7% |
| 6 | `3389` | 30 | 0.7% |
| 7 | `3306` | 29 | 0.7% |
| 8 | `8443` | 23 | 0.5% |
| 9 | `53` | 23 | 0.5% |
| 10 | `5000` | 20 | 0.5% |
| 11 | `8000` | 19 | 0.4% |
| 12 | `2222` | 19 | 0.4% |
| 13 | `993` | 18 | 0.4% |
| 14 | `1433` | 18 | 0.4% |
| 15 | `161` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4002 | 91.4% |
| 2 | `UDP` | 367 | 8.4% |
| 3 | `47` | 6 | 0.1% |
| 4 | `132` | 4 | 0.1% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `211.21.6.26` | 74 | 1.7% |
| 2 | `195.182.16.194` | 43 | 1.0% |
| 3 | `167.94.146.42` | 26 | 0.6% |
| 4 | `167.94.146.39` | 25 | 0.6% |
| 5 | `167.94.146.46` | 23 | 0.5% |
| 6 | `167.94.146.36` | 20 | 0.5% |
| 7 | `167.94.146.35` | 20 | 0.5% |
| 8 | `167.94.146.34` | 19 | 0.4% |
| 9 | `167.94.146.43` | 19 | 0.4% |
| 10 | `204.76.203.231` | 18 | 0.4% |
| 11 | `167.94.146.32` | 18 | 0.4% |
| 12 | `167.94.146.40` | 18 | 0.4% |
| 13 | `167.94.146.33` | 18 | 0.4% |
| 14 | `167.94.146.41` | 16 | 0.4% |
| 15 | `167.94.146.45` | 15 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3913 | 97.8% |
| 2 | `ACK+FIN+PSH` | 48 | 1.2% |
| 3 | `ACK+PSH` | 29 | 0.7% |
| 4 | `ACK+FIN` | 9 | 0.2% |
| 5 | `SYN+ECE+CWR` | 3 | 0.1% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4379 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `195.182.16.194` -> `34567` | 43 | 1.0% |
| 2 | `108.190.175.8` -> `23` | 12 | 0.3% |
| 3 | `186.179.103.146` -> `23` | 11 | 0.3% |
| 4 | `104.238.118.239` -> `23` | 10 | 0.2% |
| 5 | `151.101.218.13` -> `57307` | 7 | 0.2% |
| 6 | `170.51.241.187` -> `57618` | 6 | 0.1% |
| 7 | `23.64.58.37` -> `60068` | 6 | 0.1% |
| 8 | `154.58.4.13` -> `5060` | 5 | 0.1% |
| 9 | `190.13.85.83` -> `23` | 5 | 0.1% |
| 10 | `151.101.216.159` -> `54210` | 5 | 0.1% |
| 11 | `2.18.29.58` -> `58825` | 5 | 0.1% |
| 12 | `151.101.219.52` -> `62501` | 5 | 0.1% |
| 13 | `35.210.140.20` -> `3306` | 4 | 0.1% |
| 14 | `216.180.246.106` -> `8880` | 4 | 0.1% |
| 15 | `160.119.76.167` -> `5060` | 4 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-09 04:00:00:00 | 136 | 3.1% |
| 2026-12-09 05:00:00:00 | 180 | 4.1% |
| 2026-12-09 06:00:00:00 | 180 | 4.1% |
| 2026-12-09 07:00:00:00 | 179 | 4.1% |
| 2026-12-09 08:00:00:00 | 181 | 4.1% |
| 2026-12-09 09:00:00:00 | 180 | 4.1% |
| 2026-12-09 10:00:00:00 | 180 | 4.1% |
| 2026-12-09 11:00:00:00 | 180 | 4.1% |
| 2026-12-09 12:00:00:00 | 180 | 4.1% |
| 2026-12-09 13:00:00:00 | 197 | 4.5% |
| 2026-12-09 14:00:00:00 | 181 | 4.1% |
| 2026-12-09 15:00:00:00 | 180 | 4.1% |
| 2026-12-09 16:00:00:00 | 180 | 4.1% |
| 2026-12-09 17:00:00:00 | 179 | 4.1% |
| 2026-12-09 18:00:00:00 | 180 | 4.1% |
| 2026-12-09 19:00:00:00 | 189 | 4.3% |
| 2026-12-09 20:00:00:00 | 178 | 4.1% |
| 2026-12-09 21:00:00:00 | 182 | 4.2% |
| 2026-12-09 22:00:00:00 | 180 | 4.1% |
| 2026-12-09 23:00:00:00 | 183 | 4.2% |
| 2026-12-10 00:00:00:00 | 181 | 4.1% |
| 2026-12-10 01:00:00:00 | 185 | 4.2% |
| 2026-12-10 02:00:00:00 | 181 | 4.1% |
| 2026-12-10 03:00:00:00 | 193 | 4.4% |
| 2026-12-10 04:00:00:00 | 54 | 1.2% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Frankfurt am Main, Germany | 280 | 75.3% |
| 2 | New Taipei City, Taiwan | 74 | 19.9% |
| 3 | Eygelshoven, The Netherlands | 18 | 4.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `211.21.6.26` | 74 | 19.9% | Taiwan / New Taipei City / New Taipei City / Chunghwa Telecom Co. Ltd. | No apparent signal |
| 2 | `195.182.16.194` | 43 | 11.6% | Germany / Hesse / Frankfurt am Main / Amarutu Technology Ltd | No apparent signal |
| 3 | `167.94.146.42` | 26 | 7.0% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 4 | `167.94.146.39` | 25 | 6.7% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 5 | `167.94.146.46` | 23 | 6.2% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 6 | `167.94.146.36` | 20 | 5.4% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 7 | `167.94.146.35` | 20 | 5.4% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 8 | `167.94.146.34` | 19 | 5.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 9 | `167.94.146.43` | 19 | 5.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 10 | `204.76.203.231` | 18 | 4.8% | The Netherlands / Limburg / Eygelshoven / Intelligence Hosting LLC | No apparent signal |
| 11 | `167.94.146.32` | 18 | 4.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 12 | `167.94.146.40` | 18 | 4.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 13 | `167.94.146.33` | 18 | 4.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 14 | `167.94.146.41` | 16 | 4.3% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 15 | `167.94.146.45` | 15 | 4.0% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
