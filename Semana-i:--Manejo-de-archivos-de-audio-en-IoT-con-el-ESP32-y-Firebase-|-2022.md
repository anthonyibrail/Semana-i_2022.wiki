# Actividad 1

En esta actividad se hace la publicación y subscripción a tópicos empleando Python y la librería **paho.mqtt.client**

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

Para esta segunda actividad se enviarán los datos de la **Actividad 1** a una base de datos en tiempo real en Firebase. 
Para esto se tiene que tener un proyecto en Firebase y se agrega una nueva app de tipo Web. 

![01](https://user-images.githubusercontent.com/75114333/198360125-fa5befc5-0afb-42db-b646-61ef171bb2ff.jpg)

Una vez creada, se va a la Configuración del proyecto y deslizando hacia abajo se podrá ver la app que se acaba de crear, en ella se puede ver un código del cual sólo se copiará la parte de firebaseConfig y lo pondremos en nuestro código de python.

![02](https://user-images.githubusercontent.com/75114333/198360815-7b700c22-7f62-4c96-97af-9b8243d82fe8.jpg)

Para empezar con el primer programa de python se tiene que instalar la siguiente librería si tu equipo es Windows:

```python
pip install pyrebase4
```
### Ejemplos
Una vez instalado en **ejer1.py** nos permite **agregar un usuario**:

```python
import pyrebase

config = {
  "apiKey" : "AIzaSyD57f8TRtQUYN76L04l-e7QYyVSmROWiNI",
  "authDomain" : "esp32-anthony.firebaseapp.com",
  "databaseURL" : "https://esp32-anthony-default-rtdb.firebaseio.com",
  "projectId" : "esp32-anthony",
  "storageBucket" : "esp32-anthony.appspot.com",
  "messagingSenderId" : "1031989251866",
  "appId" : "1:1031989251866:web:80ebc1ffeeefb86f1ba6a3"
}

firebase = pyrebase.initialize_app(config)
auth = firebase.auth()
email = input("Please Enter Your Email : ")
password = input("Please Enter Your Password : ")
user = auth.create_user_with_email_and_password(email, password)
print("User Created Successfully")
try:
    signin = auth.sign_in_with_email_and_password(email, password)
    print("Sign In Was Successfull")
except:
    print("Invalid user or password")
auth.send_email_verification(signin['idToken'])
print("Email Verification Has Been Sent")
auth.send_password_reset_email(email)
print("We have sent an email, check your inbox ")
```

El siguiente código **ejer2.py** nos permite **agregar** elementos a nuestra base de datos:
```python
import pyrebase
config = {
  "apiKey" : "AIzaSyD57f8TRtQUYN76L04l-e7QYyVSmROWiNI",
  "authDomain" : "esp32-anthony.firebaseapp.com",
  "databaseURL" : "https://esp32-anthony-default-rtdb.firebaseio.com",
  "projectId" : "esp32-anthony",
  "storageBucket" : "esp32-anthony.appspot.com",
  "messagingSenderId" : "1031989251866",
  "appId" : "1:1031989251866:web:80ebc1ffeeefb86f1ba6a3"
}
#create authetication
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
data = {"name":"Ignacio Altamirano"}
data1 = {"job":"Periodista"}
db.child("users").push(data)
db.child("users").push(data1)
print("Data added to real time database ")
```
El siguiente código **ejer3.py** nos permite **leer** elementos a nuestra base de datos:

```python
import pyrebase
config = {
  "apiKey" : "AIzaSyD57f8TRtQUYN76L04l-e7QYyVSmROWiNI",
  "authDomain" : "esp32-anthony.firebaseapp.com",
  "databaseURL" : "https://esp32-anthony-default-rtdb.firebaseio.com",
  "projectId" : "esp32-anthony",
  "storageBucket" : "esp32-anthony.appspot.com",
  "messagingSenderId" : "1031989251866",
  "appId" : "1:1031989251866:web:80ebc1ffeeefb86f1ba6a3"
}
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
#reading some atributes of the onKey elements
all_users = db.child("users").get()
for users in all_users.each():
    print(users.val())
    print(users.key())
```

Por último, en el **ejer4.py** nos permite **cambiar** elementos a nuestra base de datos:
```python
import pyrebase
config = {
  "apiKey" : "AIzaSyD57f8TRtQUYN76L04l-e7QYyVSmROWiNI",
  "authDomain" : "esp32-anthony.firebaseapp.com",
  "databaseURL" : "https://esp32-anthony-default-rtdb.firebaseio.com",
  "projectId" : "esp32-anthony",
  "storageBucket" : "esp32-anthony.appspot.com",
  "messagingSenderId" : "1031989251866",
  "appId" : "1:1031989251866:web:80ebc1ffeeefb86f1ba6a3"
}
firebase = pyrebase.initialize_app(config)
db = firebase.database()
#create your onKey, for label elements
#update elements
db.child("users").child("Gatitos").update({"name":"Juan Camanaey"})
print("Data updated successfully ")
db.child("users").child("-NFG7SzW_7kQtt7dmoFT").update({"name":"Fulano Detal"})#-LzqIcMVMPaQKVLLjK5d is an onKey print("Data updated successfully ")
#accesing database in firebase
db = firebase.database()
#reading some atributes of the onKey elements
all_users = db.child("users").get()
for users in all_users.each():
    print(users.val())
    print(users.key())
```

***


### Enviar datos
Para poder enviar datos de la **Actividad 1** se agregan las siguientes líneas de código:
```python
import pyrebase

config = {
"apiKey": "AIzaSyD2hVFHxx6T6M-T9RpgrLSqJFySTg6D7gA",

  "authDomain": "esp32-alonso.firebaseapp.com",

  "databaseURL": "https://esp32-alonso-default-rtdb.firebaseio.com",

  "projectId": "esp32-alonso",

  "storageBucket": "esp32-alonso.appspot.com",

  "messagingSenderId": "950513851689",

  "appId": "1:950513851689:web:fa4cb47824acba2c3ceb38"
}


#create authetication
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()
```
El bloque anterior de código es para poder conectar y acceder a la base de datos en Firebase, y el siguiente código es para poder enviar los datos a Firebase:

```python
    data = {"frec": frecc, "nuc":psutil.cpu_count(), "uso": psutil.cpu_percent(4), "mem": memo[1], "prog":pro[1] }

    db.child("users").child("anthony").push(data)
    
    print("Data added to real time database ")
```
Agregando las siguientes líneas quedarían el código de la siguiente manera:
```python
from random import randint
import time
import psutil
import pyrebase

config = {
"apiKey": "AIzaSyD2hVFHxx6T6M-T9RpgrLSqJFySTg6D7gA",

  "authDomain": "esp32-alonso.firebaseapp.com",

  "databaseURL": "https://esp32-alonso-default-rtdb.firebaseio.com",

  "projectId": "esp32-alonso",

  "storageBucket": "esp32-alonso.appspot.com",

  "messagingSenderId": "950513851689",

  "appId": "1:950513851689:web:fa4cb47824acba2c3ceb38"
}


#create authetication
firebase = pyrebase.initialize_app(config)
#accesing database in firebase
db = firebase.database()

#Funcion para ver cual es la que mas consume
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
           listOfProcObjects.append(pinfo)
       except (psutil.NoSuchProcess, psutil.AccessDenied, psutil.ZombieProcess):
           pass
    # Sort list of dict by key vms i.e. memory usage
    listOfProcObjects = sorted(listOfProcObjects, key=lambda procObj: procObj['vms'], reverse=True)
    return listOfProcObjects


#Creamos un while para que cada 30 seg publique la informacion en el formato correcto
while True:
    listOfRunningProcess = getListOfProcessSortedByMemory()

    frec  = str(psutil.cpu_freq())
    frecc  = frec[17:23]

    memo = str(psutil.virtual_memory())
    memo = memo.split(",")
    memo = memo[2].split("=")

    pro = str(listOfRunningProcess[0])
    pro = pro.split(":") 
    pro = pro[3].split("'") 

    print(frecc)
    print (memo[1])
    print(pro[1])

    data = {"frec": frecc, "nuc":psutil.cpu_count(), "uso": psutil.cpu_percent(4), "mem": memo[1], "prog":pro[1] }

    db.child("users").child("anthony").push(data)
    
    print("Data added to real time database ")
    
    time.sleep(120)
```
Para poder **escribir en la base de datos de los demás compañeros** sólo se tiene que cambiar el código la parte de **config** con los valores de la base datos de la otra persona.

### Evidencia
En el siguiente link se puede ver el video del funcionamiento de ambos códigos: [Actividad 2 - Video](https://youtu.be/cQbwaj1FCDA)

https://user-images.githubusercontent.com/75114333/198366282-31b5944e-6b84-4bf7-a98a-46efb1d8b29a.mp4

***