# pyOCD-SAMD
https://pyocd.io/

```
installing with python(3)
> python -mpip install -U pyocd

when starting and an error for libusb is shown
put libusb-1.0.dll in the same directory as python.exe
```

```
when target is not available, install package with
> pyocd pack install ATSAMD21G18A
```

```
list all available probes
> pyocd list --probes
```

```
list all available targets  
> pyocd list --targets
```

```
using rtt 
> pyocd rtt -t atsamd21g15a

a specific probe can be used with
> pyocd rtt -t atsamd21g15a -uid 5PJXXG3HTQ4TZ
```
