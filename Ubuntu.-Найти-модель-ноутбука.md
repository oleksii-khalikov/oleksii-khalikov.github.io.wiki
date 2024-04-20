Заголовок чисто SEO-ный получился 🙂

Но вопрос стоял именно так.

Получить информацию о производителе аппаратной части машины можно с помощью dmidecode.

Пример с EC2 инстанса в AWS:

```bash
$ sudo dmidecode | grep -A 9 "System Information"
System Information
        Manufacturer: Xen
        Product Name: HVM domU
        Version: 4.2.amazon
        Serial Number: ec2b4a9c-b5bf-9dc7-291c-ce5039783a83
        UUID: EC2B4A9C-B5BF-9DC7-291C-CE5039783A83
        Wake-up Type: Power Switch
        SKU Number: Not Specified
        Family: Not Specified
```

И ноутбук:
```bash
$ sudo dmidecode | grep -A 9 "System Information"
[sudo] password for setevoy: 
System Information
        Manufacturer: Acer
        Product Name: Aspire 3750G
        Version: V1.04
        Serial Number: LXRPB0C001125024C26500
        UUID: D6922F00-031B-8148-3EFE-E06995ADD686
        Wake-up Type: Power Switch
        SKU Number: HuronRiver_CRB
        Family: Intel_Mobile
```
А после прочтения мануала — ещё и так:
```bash
$ sudo dmidecode -t 1, 12, 15, 23, 32
# dmidecode 2.12
SMBIOS 2.7 present.

Handle 0x0001, DMI type 1, 27 bytes
System Information
        Manufacturer: Acer
        Product Name: Aspire 3750G
        Version: V1.04
        Serial Number: LXRPB0C001125024C26500
        UUID: D6922F00-031B-8148-3EFE-E06995ADD686
        Wake-up Type: Power Switch
        SKU Number: HuronRiver_CRB
        Family: Intel_Mobile
```
