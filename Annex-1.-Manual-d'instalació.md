# 1. Descarga

# 2. Instalació paquests npm

# 3. Configuració supervisord

Supervisor és una eina que permet gestionar processos de manera senzilla. Aquesta secció explica com configurar-lo per controlar una aplicació Node.js.

### Arxiu de configuració

El fitxer de configuració del Supervisor es troba a:

```
/etc/supervisor/conf.d/supervisord.conf
```

A continuació, tens un exemple de configuració per una aplicació Node.js:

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