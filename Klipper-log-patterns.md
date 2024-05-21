## Starting to connect to MCU (for identify)
```
mcu '{NAME}' Starting {TYPE} connect
```
NAME is the name of the mcu section 'mcu' for the default one.
TYPE is the type of connection.  `serial` or `CAN`. Can be blank for other types. If blank, one space is omitted
```
mcu '(\w+)' Starting (?:(\w) )connect
```

## Identified MCU
```
Loaded MCU '{NAME}' 123 Commands ({BUILD_INFO})
```

## Configuring MCU
```
Sending MCU '{NAME}' printer configuration...
```

## Configured mcu
```
Configured MCU '{NAME} (1234 moves)
```