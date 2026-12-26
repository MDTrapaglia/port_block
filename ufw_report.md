# UFW Block Report

- Log: `/var/log/ufw.log`
- Window: last 24.0 hours
- Total blocks: 21
- Unique source IPs: 3
- Unique countries/cities (24h): 2
- Unique destination ports: 8

## Top destination ports
| # | Destination port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `55460` | 6 | 28.6% |
| 2 | `55444` | 4 | 19.0% |
| 3 | `68` | 4 | 19.0% |
| 4 | `39766` | 3 | 14.3% |
| 5 | `36263` | 1 | 4.8% |
| 6 | `39760` | 1 | 4.8% |
| 7 | `33986` | 1 | 4.8% |
| 8 | `46972` | 1 | 4.8% |

## Top protocols
| # | Protocol | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `TCP` | 16 | 76.2% |
| 2 | `UDP` | 5 | 23.8% |

## Top source IPs
| # | Source IP | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `149.154.166.110` | 16 | 76.2% |
| 2 | `192.168.100.1` | 4 | 19.0% |
| 3 | `66.132.172.248` | 1 | 4.8% |

## Top TCP flag patterns
| # | Flags | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `ACK+FIN` | 16 | 100.0% |

## Top inbound interfaces (IN)
| # | Interface | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `eth0` | 17 | 81.0% |
| 2 | `wlan0` | 4 | 19.0% |

## Top source IP -> destination port
| # | Source IP -> port | Count | % |
| ---: | --- | ---: | ---: |
| 1 | `149.154.166.110` -> `55460` | 6 | 28.6% |
| 2 | `149.154.166.110` -> `55444` | 4 | 19.0% |
| 3 | `192.168.100.1` -> `68` | 4 | 19.0% |
| 4 | `149.154.166.110` -> `39766` | 3 | 14.3% |
| 5 | `66.132.172.248` -> `36263` | 1 | 4.8% |
| 6 | `149.154.166.110` -> `39760` | 1 | 4.8% |
| 7 | `149.154.166.110` -> `33986` | 1 | 4.8% |
| 8 | `149.154.166.110` -> `46972` | 1 | 4.8% |

## Blocks per hour (UTC)
| Hour (UTC) | Count | % |
| :--- | ---: | ---: |
| 2026-12-25 07:00:00:00 | 1 | 4.8% |
| 2026-12-25 22:00:00:00 | 16 | 76.2% |
| 2026-12-25 23:00:00:00 | 2 | 9.5% |
| 2026-12-26 00:00:00:00 | 2 | 9.5% |

## Top source countries/cities
| # | Location | Count | % |
| ---: | --- | ---: | ---: |
| 1 | Amsterdam, Netherlands | 16 | 76.2% |
| 2 | private | 4 | 19.0% |
| 3 | Ann Arbor, United States | 1 | 4.8% |

## Geolocation (max 15 IPs)
| # | Source IP | Count | % | Location | Network / hint |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | `149.154.166.110` | 16 | 76.2% | Netherlands / North Holland / Amsterdam / Telegram Messenger Amsterdam Network | No apparent signal |
| 2 | `192.168.100.1` | 4 | 19.0% | private | Private/CGNAT |
| 3 | `66.132.172.248` | 1 | 4.8% | United States / Michigan / Ann Arbor / Censys Inc | No apparent signal |

## Charts
![Top destination ports](ufw_plots/ufw_top_ports.jpg)
![Top source countries/cities](ufw_plots/ufw_top_locations.jpg)
![Blocks per hour (UTC)](ufw_plots/ufw_hourly.jpg)
![Block map](ufw_plots/ufw_geo_map.jpg)
