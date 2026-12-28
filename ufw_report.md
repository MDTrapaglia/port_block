# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 5
- Unique source IPs: 2
- Unique countries/cities (24h): 2
- Unique destination ports: 3

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `49676` | 3 | 60.0% |
| 2 | `47806` | 1 | 20.0% |
| 3 | `53890` | 1 | 20.0% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 4 | 80.0% |
| 2 | `UDP` | 1 | 20.0% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `149.154.166.110` | 4 | 80.0% |
| 2 | `35.203.210.12` | 1 | 20.0% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `ACK+FIN` | 4 | 100.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 5 | 100.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `149.154.166.110` -> `49676` | 3 | 60.0% |
| 2 | `35.203.210.12` -> `47806` | 1 | 20.0% |
| 3 | `149.154.166.110` -> `53890` | 1 | 20.0% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-27 10:00:00:00 | 1 | 20.0% |
| 2026-12-27 22:00:00:00 | 4 | 80.0% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Amsterdam, Netherlands | 4 | 80.0% |
| 2 | London, United Kingdom | 1 | 20.0% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `149.154.166.110` | 4 | 80.0% | Netherlands / North Holland / Amsterdam / Telegram Messenger Amsterdam Network | No apparent signal |
| 2 | `35.203.210.12` | 1 | 20.0% | United Kingdom / England / London / Google Cloud (europe-west2) | Hosting/Cloud (google cloud) |

## VPN/Proxy/Hosting suspicion (heuristic)
| # | Source IP | Count | % | Suspicion | Location |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `35.203.210.12` | 1 | 100.0% | Hosting/Cloud (google cloud) | United Kingdom / England / London / Google Cloud (europe-west2) |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
