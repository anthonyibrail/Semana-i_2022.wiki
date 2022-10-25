# Actividad 1

En esta actividad se hace la Publicación y subscripción a tópicos empleando Python y la librería **paho.mqtt.client**

Para poder utilizar esta librería primero se tiene que instalar con el siguiente comando en la terminal:
```python
pip install paho-mqtt
```

La siguiente librería que se instala es **psutil**, esta librería nos permite obtener los datos del CPU. Para instalar dicha librería se utiliza el siguiente comando en la terminal: 
```python
pip install psutil
```

***
### Primer código
1. Empezamos con el código para enviar datos, para esto importamos las siguientes librerías
```python
import paho.mqtt.client as paho
import time
import psutil
```

Se utilizan las siguientes dos funciones para ver el mid y ver qué procesos están activos en el CPU:
```python
def on_publish(client, userdata, mid):
    print("mid: "+str(mid))

def getListOfProcessSortedByMemory():
    '''
    Get list of running process sorted by Memory Usage
    '''
    listOfProcObjects = []
    # Iterate over the list
    for proc in psutil.process_iter():
       try:
           # Fetch process details as dict
           pinfo = proc.as_dict(attrs=['pid', 'name', 'username'])
           pinfo['vms'] = proc.memory_info().vms / (1024 * 1024)
           # Append dict to list
           listOfProcObjects.append(pinfo);
       except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
           pass
    # Sort list of dict by key vms i.e. memory usage
    listOfProcObjects = sorted(listOfProcObjects, key=lambda procObj: procObj['vms'], reverse=True)
    return listOfProcObjects
```

Se conecta al broker y se inicializa el loop para seguir enviando los datos:
```python
client = paho.Client()
client.on_publish = on_publish
client.connect("broker.mqttdashboard.com", 1883)
client.loop_start()
```

Se inicia con el siguiente while:
```python
while True:

    #Se obtiene el str de frecuencia y se hace split al string hasta conseguir el numero de la frecuencia
    f = psutil.cpu_freq()
    fr = str(f).split(",")
    frec = fr[0].split("=")
    (rc, mid) = client.publish("anthony/frec", str(frec[1]), qos=1)
    print("CPU frequency", psutil.cpu_freq())

    #Se obtiene el numero de cores del CPU
    nuc = psutil.cpu_count()
    (rc) = client.publish("anthony/nuc", str(nuc), qos=1)
    print("Number of cores in system", psutil.cpu_count())

    #Se obtiene el porcentaje de uso de CPU
    uso = psutil.cpu_percent(4)
    (rc) = client.publish("anthony/uso", str(uso), qos=1)
    print('The CPU usage is: ', psutil.cpu_percent(4))
    
    #Se obtiene el string de virtual memory y se hace split hasta obtener el numero de porcentaje de uso de memoria
    m = psutil.virtual_memory()
    me = str(m).split(",")
    mem = me[2].split("=")
    (rc) = client.publish("anthony/mem", str(mem[1]), qos=1)
    print("Porcentaje de memoria: ", psutil.virtual_memory())

    #Se obtiene el proceso activo que mas recursos ocupa y se hace split hasta conseguir el nombre del proceso 
    listOfRunningProcess = getListOfProcessSortedByMemory()
    p = listOfRunningProcess[0]
    pr = str(p).split(",")
    str_match1 = [s for s in pr if "'name'" in s]
    proc = str(str_match1).split("'")
    (rc) = client.publish("anthony/proc", str(proc[3]), qos=1)
    print("Proceso: ", listOfRunningProcess[0])

    time.sleep(30)
```
Como se puede ver la creación de mis tópicos son los siguientes:
* anthony/frec
* anthony/nuc
* anthony/uso
* anthony/mem
* anthony/proc
En donde anthony es el nombre del usuario y después de / es el descriptor del dato que se envía.

***
### Segundo código
2. En el segundo código se reciben los datos por medio de la subscripción, para empezar, se importa la siguiente librería: 
```python
import paho.mqtt.client as paho
```
Luego se inicializan los arreglos donde se guardarán los datos de los demás CPU de los compañeros y el de uno: 
```python
# Inicializacion de arreglos
frec_Count = [0,0,2000,0,0,0,0]
nuc_Count = [0,0,4,0,0,0,0]
uso_Count = [0,0,12,0,0,0,0]
mem_Count = [0,0,55,0,0,0,0]
proc_Count = ["","","zoom.exe","","","",""]
```
**NOTA:** En la posición 2 de los arreglos se tuvo que poner valores dado que hubo una situación con un usuario.

La siguiente función muestra los tópicos que se subscribieron: 
```python
def on_subscribe(client, userdata, mid, granted_qos):
    print("Subscribed: "+str(mid)+" "+str(granted_qos))
```

En la siguiente función se manda a imprimir los datos mediante los tópicos de los compañeros del curso:
```python
def on_message(client, userdata, msg):
    """ USUARIOS """
    #dafne
    if(msg.topic == "dafne/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[0] = float(data[1])
    
    if(msg.topic == "dafne/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[0] = int(data[1])

    if(msg.topic == "dafne/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[0] = float(data[1])

    if(msg.topic == "dafne/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[0] = float(data[1])
    
    if(msg.topic == "dafne/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[0] = str(data[1])
    
    #miles
    if(msg.topic == "miles/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[1] = float(data[1])
    
    if(msg.topic == "miles/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[1] = int(data[1])

    if(msg.topic == "miles/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[1] = float(data[1])

    if(msg.topic == "miles/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[1] = float(data[1])
    
    if(msg.topic == "miles/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[1] = str(data[1])

    #dafne_badillo
    """ if(msg.topic == "dafne_badillo/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[2] = float(data[1])
    
    if(msg.topic == "dafne_badillo/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[2] = int(data[1])

    if(msg.topic == "dafne_badillo/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[2] = float(data[1])

    if(msg.topic == "dafne_badillo/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[2] = float(data[1])
    
    if(msg.topic == "dafne_badillo/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[2] = str(data[1]) """

    #victor
    if(msg.topic == "victor/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[3] = float(data[1])
    
    if(msg.topic == "victor/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[3] = int(data[1])

    if(msg.topic == "victor/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[3] = float(data[1])

    if(msg.topic == "victor/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[3] = float(data[1])
    
    if(msg.topic == "victor/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[3] = str(data[1])
    
    #joseduardo
    if(msg.topic == "joseduardo/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[4] = float(data[1])
    
    if(msg.topic == "joseduardo/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[4] = int(data[1])

    if(msg.topic == "joseduardo/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[4] = float(data[1])

    if(msg.topic == "joseduardo/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[4] = float(data[1])
    
    if(msg.topic == "joseduardo/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[4] = str(data[1])

    #alonso
    if(msg.topic == "alonso/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[5] = float(data[1])
    
    if(msg.topic == "alonso/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[5] = int(data[1])

    if(msg.topic == "alonso/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[5] = float(data[1])

    if(msg.topic == "alonso/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[5] = float(data[1])
    
    if(msg.topic == "alonso/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[5] = str(data[1])

    #anthony
    if(msg.topic == "anthony/frec"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        frec_Count[6] = float(data[1])
    
    if(msg.topic == "anthony/nuc"):
        data = str(msg.payload).split("'")
        print(int(data[1]))
        nuc_Count[6] = int(data[1])

    if(msg.topic == "anthony/uso"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        uso_Count[6] = float(data[1])

    if(msg.topic == "anthony/mem"):
        data = str(msg.payload).split("'")
        print(float(data[1]))
        mem_Count[6] = float(data[1])
    
    if(msg.topic == "anthony/proc"):
        data = str(msg.payload).split("'")
        print(str(data[1]))
        proc_Count[6] = str(data[1])
```
**NOTA:** Se comentó el código del usuario dafne_badillo ya que dicho usuario tuvo una situación con los datos, esto ya se mencionó en la NOTA anterior.
Dentro de la misma función se colocan los siguientes prints para ver el comportamiento del llenado de los arreglos y con ello buscar el mínimo y el máximo de los datos y en los datos de los procesos se imprime una lista con las aplicaciones.
```python
    print("Arreglo de frecuencias:  ", frec_Count)
    print("Arreglo de cores:    ", nuc_Count)
    print("Arreglo de porcentaje de uso:    ", uso_Count)
    print("Arreglo de porcentaje de memoria:    ", mem_Count)
    print("Arreglo de procesos:    ", proc_Count)
    print("\n--------------------")
    print("La frecuencia max es: ", max(frec_Count))
    print("Mi frecuencia es: ", frec_Count[6])
    print("La frecuencia min es: ", min(frec_Count))
    print("\n--------------------")
    print("El número de cores max es: ", max(nuc_Count))
    print("Mi número de cores es: ", nuc_Count[6])
    print("El número de cores min es: ", min(nuc_Count))
    print("\n--------------------")
    print("El porcentaje de uso de CPU max es: ", max(uso_Count))
    print("Mi porcentaje de uso de CPU es: ", uso_Count[6])
    print("El porcentaje de uso de CPU min es: ", min(uso_Count))
    print("\n--------------------")
    print("El porcentaje de memoria usado max es: ", max(mem_Count))
    print("Mi porcentaje de memoria usado es: ", mem_Count[6])
    print("El porcentaje de memoria usado min es: ", min(mem_Count))
    print("\n--------------------")
    print("Lista de procesos: ")
    for item in proc_Count:
        print(item)
```

Se hace la conexión al broker y se hace las impresiones de las funciones:
```python
client = paho.Client()
client.on_subscribe = on_subscribe
client.on_message = on_message
client.connect("broker.mqttdashboard.com", 1883)
```
Finalmente se realiza la subscripción mediante los tópicos y se hace el loop infinito para seguir recopilando los datos:
```python
""" USUARIOS """

#dafne
client.subscribe("dafne/frec", qos=1)
client.subscribe("dafne/nuc", qos=1)
client.subscribe("dafne/uso", qos=1)
client.subscribe("dafne/mem", qos=1)
client.subscribe("dafne/proc", qos=1)

#miles
client.subscribe("miles/frec", qos=1)
client.subscribe("miles/nuc", qos=1)
client.subscribe("miles/uso", qos=1)
client.subscribe("miles/mem", qos=1)
client.subscribe("miles/proc", qos=1)

#dafne_badillo
# client.subscribe("dafne_badillo/frec", qos=1)
# client.subscribe("dafne_badillo/nuc", qos=1)
# client.subscribe("dafne_badillo/uso", qos=1)
# client.subscribe("dafne_badillo/mem", qos=1)
# client.subscribe("dafne_badillo/proc", qos=1)

#victor
client.subscribe("victor/frec", qos=1)
client.subscribe("victor/nuc", qos=1)
client.subscribe("victor/uso", qos=1)
client.subscribe("victor/mem", qos=1)
client.subscribe("victor/proc", qos=1)

#joseduardo
client.subscribe("joseduardo/frec", qos=1)
client.subscribe("joseduardo/nuc", qos=1)
client.subscribe("joseduardo/uso", qos=1)
client.subscribe("joseduardo/mem", qos=1)
client.subscribe("joseduardo/proc", qos=1)

#alonso
client.subscribe("alonso/frec", qos=1)
client.subscribe("alonso/nuc", qos=1)
client.subscribe("alonso/uso", qos=1)
client.subscribe("alonso/mem", qos=1)
client.subscribe("alonso/proc", qos=1)

#anthony
client.subscribe("anthony/frec", qos=1)
client.subscribe("anthony/nuc", qos=1)
client.subscribe("anthony/uso", qos=1)
client.subscribe("anthony/mem", qos=1)
client.subscribe("anthony/proc", qos=1)

client.loop_forever()
```
### Evidencia
En el siguiente link se puede ver el video del funcionamiento de ambos códigos: [Actividad 1 - Video](https://youtu.be/v_g0m4Bu2Co)

https://user-images.githubusercontent.com/75114333/197657074-bcfa5ef3-c023-42b4-9013-dd93006df749.mp4

***
# Actividad 2