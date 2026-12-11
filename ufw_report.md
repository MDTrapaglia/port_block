# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 4374
- Unique source IPs: 2432
- Unique countries/cities (24h): 254
- Unique destination ports: 2602

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `23` | 73 | 1.7% |
| 2 | `22` | 67 | 1.5% |
| 3 | `8080` | 39 | 0.9% |
| 4 | `5060` | 37 | 0.8% |
| 5 | `1433` | 35 | 0.8% |
| 6 | `53` | 34 | 0.8% |
| 7 | `3389` | 28 | 0.6% |
| 8 | `3306` | 19 | 0.4% |
| 9 | `8443` | 19 | 0.4% |
| 10 | `5901` | 18 | 0.4% |
| 11 | `9200` | 18 | 0.4% |
| 12 | `161` | 17 | 0.4% |
| 13 | `5985` | 16 | 0.4% |
| 14 | `6443` | 16 | 0.4% |
| 15 | `8000` | 16 | 0.4% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 3943 | 90.1% |
| 2 | `UDP` | 422 | 9.6% |
| 3 | `47` | 5 | 0.1% |
| 4 | `132` | 2 | 0.0% |
| 5 | `4` | 1 | 0.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.52` | 133 | 3.0% |
| 2 | `167.94.146.44` | 27 | 0.6% |
| 3 | `167.94.146.38` | 26 | 0.6% |
| 4 | `167.94.146.47` | 25 | 0.6% |
| 5 | `167.94.146.33` | 25 | 0.6% |
| 6 | `167.94.146.41` | 23 | 0.5% |
| 7 | `167.94.146.45` | 22 | 0.5% |
| 8 | `167.94.146.37` | 22 | 0.5% |
| 9 | `167.94.146.34` | 21 | 0.5% |
| 10 | `167.94.146.35` | 20 | 0.5% |
| 11 | `167.94.146.40` | 20 | 0.5% |
| 12 | `204.76.203.231` | 19 | 0.4% |
| 13 | `167.94.146.43` | 18 | 0.4% |
| 14 | `66.132.224.46` | 18 | 0.4% |
| 15 | `151.101.218.73` | 15 | 0.3% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `SYN` | 3866 | 98.0% |
| 2 | `ACK+FIN+PSH` | 36 | 0.9% |
| 3 | `ACK+PSH` | 21 | 0.5% |
| 4 | `ACK+FIN` | 12 | 0.3% |
| 5 | `SYN+ECE+CWR` | 8 | 0.2% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 4368 | 99.9% |
| 2 | `wlan0` | 6 | 0.1% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `216.180.246.52` -> `5901` | 8 | 0.2% |
| 2 | `216.180.246.52` -> `6443` | 8 | 0.2% |
| 3 | `216.180.246.52` -> `7443` | 8 | 0.2% |
| 4 | `216.180.246.52` -> `5900` | 7 | 0.2% |
| 5 | `216.180.246.52` -> `6066` | 7 | 0.2% |
| 6 | `216.180.246.52` -> `5904` | 6 | 0.1% |
| 7 | `216.180.246.52` -> `5985` | 6 | 0.1% |
| 8 | `216.180.246.52` -> `5986` | 6 | 0.1% |
| 9 | `216.180.246.52` -> `6002` | 6 | 0.1% |
| 10 | `216.180.246.52` -> `6036` | 6 | 0.1% |
| 11 | `151.101.218.73` -> `60657` | 6 | 0.1% |
| 12 | `170.51.247.49` -> `60993` | 6 | 0.1% |
| 13 | `151.101.218.73` -> `61067` | 6 | 0.1% |
| 14 | `151.243.11.230` -> `53` | 6 | 0.1% |
| 15 | `192.168.100.1` -> `68` | 6 | 0.1% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-10 04:00:00:00 | 134 | 3.1% |
| 2026-12-10 05:00:00:00 | 180 | 4.1% |
| 2026-12-10 06:00:00:00 | 178 | 4.1% |
| 2026-12-10 07:00:00:00 | 182 | 4.2% |
| 2026-12-10 08:00:00:00 | 178 | 4.1% |
| 2026-12-10 09:00:00:00 | 194 | 4.4% |
| 2026-12-10 10:00:00:00 | 214 | 4.9% |
| 2026-12-10 11:00:00:00 | 182 | 4.2% |
| 2026-12-10 12:00:00:00 | 176 | 4.0% |
| 2026-12-10 13:00:00:00 | 184 | 4.2% |
| 2026-12-10 14:00:00:00 | 182 | 4.2% |
| 2026-12-10 15:00:00:00 | 180 | 4.1% |
| 2026-12-10 16:00:00:00 | 180 | 4.1% |
| 2026-12-10 17:00:00:00 | 178 | 4.1% |
| 2026-12-10 18:00:00:00 | 182 | 4.2% |
| 2026-12-10 19:00:00:00 | 182 | 4.2% |
| 2026-12-10 20:00:00:00 | 179 | 4.1% |
| 2026-12-10 21:00:00:00 | 181 | 4.1% |
| 2026-12-10 22:00:00:00 | 180 | 4.1% |
| 2026-12-10 23:00:00:00 | 179 | 4.1% |
| 2026-12-11 00:00:00:00 | 180 | 4.1% |
| 2026-12-11 01:00:00:00 | 181 | 4.1% |
| 2026-12-11 02:00:00:00 | 178 | 4.1% |
| 2026-12-11 03:00:00:00 | 184 | 4.2% |
| 2026-12-11 04:00:00:00 | 46 | 1.1% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Frankfurt am Main, Germany | 249 | 57.4% |
| 2 | Massy, France | 133 | 30.6% |
| 3 | Eygelshoven, The Netherlands | 19 | 4.4% |
| 4 | Ann Arbor, United States | 18 | 4.1% |
| 5 | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | 15 | 3.5% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.52` | 133 | 30.6% | France / Île-de-France / Massy / Google LLC | Hosting/Cloud (google llc) |
| 2 | `167.94.146.44` | 27 | 6.2% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 3 | `167.94.146.38` | 26 | 6.0% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 4 | `167.94.146.47` | 25 | 5.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 5 | `167.94.146.33` | 25 | 5.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 6 | `167.94.146.41` | 23 | 5.3% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 7 | `167.94.146.45` | 22 | 5.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 8 | `167.94.146.37` | 22 | 5.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 9 | `167.94.146.34` | 21 | 4.8% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 10 | `167.94.146.35` | 20 | 4.6% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 11 | `167.94.146.40` | 20 | 4.6% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 12 | `204.76.203.231` | 19 | 4.4% | The Netherlands / Limburg / Eygelshoven / Intelligence Hosting LLC | No apparent signal |
| 13 | `167.94.146.43` | 18 | 4.1% | Germany / Hesse / Frankfurt am Main / Censys, Inc. | No apparent signal |
| 14 | `66.132.224.46` | 18 | 4.1% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |
| 15 | `151.101.218.73` | 15 | 3.5% | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. | CDN/Edge (fastly) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `216.180.246.52` | 133 | 89.9% | Hosting/Cloud (google llc) | France / Île-de-France / Massy / Google LLC |
| 2 | `151.101.218.73` | 15 | 10.1% | CDN/Edge (fastly) | Argentina / Buenos Aires F.D. / Buenos Aires / Fastly, Inc. |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
