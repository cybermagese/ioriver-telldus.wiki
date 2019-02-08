Format for energy meters on Telldus:

Local API getSensorInfo reply with comments:
`{ data:`
`[ { name: 'watt', scale: 5, value: 5.096 }, //scale=5 => 5.096 A`
`{ name: 'watt', scale: 4, value: 231.89 }, //scale=4 => 231.89 V`
`{ name: 'watt', scale: 2, value: 1177.189 }, //scale=2 => 1177.189 W`
`{ name: 'watt', scale: 0, value: 139.79 } ], //scale=0 => 139.79 kWh`
`id: 18,`
`model: 'n/a',`
`name: 'Elmätare',`
`protocol: 'zwave',`
`sensorId: 18 }`

This is a custom Telldus format and the same om Z-Wave and 433