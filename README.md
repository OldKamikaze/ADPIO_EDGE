# ADPIO EDGE - WEB-BASED IOT AUTOMATION PLATFORM FOR EDGE DEVICES

## [PROJECT'S WEBSITE: ADPIO EDGE](https://adpioedge.com)


Build around main fundamentals: 
1. Datapoints aggregation and integration
2. Flow based programming
3. GUI builder.
4. Data visualization, including trend engine

## Current Major Issues 
1. BACnet And MQTT - read only, write mode coming soon.

Dependencies for Python:
```
    python313 +

#FastAPI
   uvicorn
   uvloop (optional)
   fastapi
   ujson
   psutil #For CPU Info

#SQLMODEL
   sqlmodel
   greenlet
   sqlalchemy[asyncio]

#Following for bacpypes3
   bacpypes3

#amqtt
   amqtt

```


## QUICK START
Instructions on getting started:
1. `./start_adpio.sh` or `./start_adpio.sh debug`
2. Open <http://localhost:8000>
3. Login with default credentials admin/admin

More info and documents can be found at [ADPIO EDGE DOCUMENTATION](https://adpioedge.com/docs/install/run) 
   

## SETTINGS:
Edit /home/user/.ADPIOEDGE/settings.json 

python_exe       (python) - python prefix, change only if prefix is not python. (ex python3)\
win32_VM         ("")     - virtual memory path for Windows\
terminal.gui     (true)   - output terminal in os terminal or web interface\
terminal.virtual (true)   - save output to virtual memory or HDD\

[More Settings](https://adpioedge.com/docs/install/settings) 