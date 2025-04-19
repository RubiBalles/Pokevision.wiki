# 1. Descarga

### Requisits previs

Abans de començar, assegura-se que el servidor té el sistema operatiu actualitzat:

```bash
sudo apt update
```

### Instal·lar Node.js

Per instal·lar una versió moderna de Node.js (via NodeSource):

```bash
curl -fsSL https://deb.nodesource.com/setup_23.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Això instal·la dos programes importants:

- `node`: l’intèrpret de JavaScript.
- `npm`: el gestor de paquets de Node.js.

---

### Crear l’estructura de l' aplicació

Executar al servidor:

```bash
mkdir -p ~/app/public
cd ~/app
```

#### Exemple de fitxer `index.js`:

```js
const express = require('express');
const app = express();
const port = process.env.PORT || 80;

app.use(express.static('public'));

app.get('/', (req, res) => {
  res.send('Hola món!');
});

app.listen(port, () => {
  console.log(`Servidor actiu al port ${port}`);
});
```

#### Crear el fitxer `package.json`

Crear amb:

```bash
npm init -y
```

I després instal·lar les dependències:

```bash
npm install --save express
```

---

### Executar l'aplicació manualment

```bash
node index.js
```

Accedir a l'aplicació des del navegador:

```
https://prova.ltim.uib.es
```
# 2. Instalació paquests npm
Una vegada estigui instal·lat Node.js i es tengui accés al servidor, es podràn instal·lar biblioteques i mòduls mitjançant **npm**, el gestor de paquets de Node.js.

---

### 1. Inicialitzar el projecte

Des del directori de l' aplicació:

```bash
npm init
```

Això generarà el fitxer `package.json`, que descriu l' aplicació i les seves dependències. Es poden acceptar les opcions per defecte o personalitzar-les.

---

### 2. Instal·lar un paquet

Per afegir paquets a l' aplicació:

```bash
npm install --save express
```

L’opció `--save` afegeix el paquet com a dependència al fitxer `package.json`.

Exemples útils:

```bash
npm install --save is-prime
npm install --save socket.io
```

---

### 3. Exemple de `package.json`

```json
{
  "name": "app",
  "version": "1.0.0",
  "description": "Exemple d'aplicació amb Node.js",
  "main": "index.js",
  "type": "module",
  "scripts": {
    "start": "node index.js"
  },
  "author": "Ruben i Montero",
  "license": "ISC",
  "dependencies": {
    "express": "^4.18.2",
    "is-prime": "^1.0.1",
    "socket.io": "^4.7.2"
  }
}
```

---

### 4. Comprovar instal·lació

Una vegada instal·lats els paquets, es poden veure les dependències amb:

```bash
npm list
```
---

### 5. Ignorar carpetes innecessàries

Afegir `node_modules` a `.gitignore` si per Git:

**`.gitignore`**
```
node_modules/
```
---

### 6. Executar el projecte

Amb tot configurat:

```bash
node index.js
```

---

# 3. Configuració supervisord

Supervisor és una eina que permet gestionar processos de manera senzilla. Aquesta secció explica com configurar-lo per controlar una aplicació Node.js.

### Arxiu de configuració

El fitxer de configuració del Supervisor es troba a:

```
/etc/supervisor/conf.d/supervisord.conf
```

A continuació, un exemple de configuració per una aplicació Node.js:

```ini
# Exemple de programa Node.js
[program:app]
# Directori on s’ha d’executar l’aplicació
directory=/home/prova/app

# Comanda per iniciar l’aplicació
command=/usr/bin/node index.js

# Reiniciar automàticament
autorestart=true

# Usuari i grup amb els quals s’executarà
user=prova
group=prova

# Fitxers de registre
stdout_logfile=/home/prova/logs/app.log
stderr_logfile=/home/prova/logs/app.err.log

# Variables d’entorn
environment=NODE_ENV="production",PORT="80"
```

---

### Actualitzar la configuració
Quan s'hagi fet canvis al fitxer de configuració, s'ha d'indicar al Supervisor que torni a llegir i aplicar la nova configuració:

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

---

### Reiniciar un servei

Per reiniciar l’aplicació controlada per Supervisor:

```bash
sudo supervisorctl restart app
```

---

### Consultar els logs

Per consultar els registres de sortida i d'error de diverses maneres:

#### Logs des de `supervisorctl`:
```bash
sudo supervisorctl tail app
sudo supervisorctl tail -f app          # En temps real (stdout)
sudo supervisorctl tail app stderr
sudo supervisorctl tail -f app stderr   # En temps real (stderr)
```

#### Logs directament amb comandes Unix:
```bash
cat ~/logs/app.log
less ~/logs/app.log
tail -f ~/logs/app.log
```

---
Aquesta configuració ajuda a assegurar que l'aplicació es manté activa i supervisada automàticament.

# 4. Altre informació rellevant