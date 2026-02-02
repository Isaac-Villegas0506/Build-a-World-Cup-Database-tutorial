# World Cup Database Project

[🇪🇸 Leer en Español](./README.es.md) | [🇬🇧 Read in English](#english-version)

---

## ⚠️ IMPORTANT - READ FIRST

### 📋 **All Commands Are Copy-Paste Ready!**
Every command in this tutorial is designed to be **copied and pasted directly** into your terminal. No modifications needed!

### 🔄 **Having Issues? Start Fresh!**
If you're experiencing problems with an existing project:

1. **Delete your old database:**
   ```bash
   psql --username=freecodecamp --dbname=postgres -c "DROP DATABASE IF EXISTS worldcup;"
   ```

2. **Delete old project files:**
   ```bash
   rm -rf games.csv insert_data.sh queries.sh worldcup.sql
   ```

3. **Follow this tutorial from the beginning** - All commands are ready to copy and paste!

---

## English Version

### Project Overview
This project creates a PostgreSQL database to store World Cup tournament data from 2014 and 2018, including teams, games, and statistics.

### Prerequisites
- PostgreSQL installed
- Access to `psql` terminal
- Basic knowledge of SQL and Bash scripting

### Step-by-Step Setup

#### 1. Create the Database
Connect to PostgreSQL:
```bash
psql --username=freecodecamp --dbname=postgres
```

Inside the PostgreSQL prompt, run:
```sql
CREATE DATABASE worldcup;
\c worldcup

CREATE TABLE teams (
  team_id SERIAL PRIMARY KEY,
  name VARCHAR UNIQUE NOT NULL
);

CREATE TABLE games (
  game_id SERIAL PRIMARY KEY,
  year INT NOT NULL,
  round VARCHAR NOT NULL,
  winner_id INT REFERENCES teams(team_id) NOT NULL,
  opponent_id INT REFERENCES teams(team_id) NOT NULL,
  winner_goals INT NOT NULL,
  opponent_goals INT NOT NULL
);

\q
```

#### 2. Set File Permissions
Make the scripts executable:
```bash
chmod +x insert_data.sh queries.sh
```

#### 3. Insert Data
Run the insert script:
```bash
./insert_data.sh
```

This will:
- Truncate existing data
- Insert 24 unique teams
- Insert 32 game records

#### 4. Run Queries
Execute the queries script:
```bash
./queries.sh
```

#### 5. Create Database Dump
Generate the SQL dump file:
```bash
pg_dump -cC --inserts -U freecodecamp worldcup > worldcup.sql
```

### Expected Results
- **Total goals from winning teams:** 68
- **Total goals combined:** 90
- **Average goals (winning teams):** 2.13
- **Maximum goals in one game:** 7
- **2018 Champion:** France
- **2014 Champion:** Germany

### Files Included
- `games.csv` - Raw data file with match information
- `insert_data.sh` - Script to populate the database
- `queries.sh` - Script with predefined queries
- `worldcup.sql` - Database dump file

### Troubleshooting
If you encounter "Border style is 2" errors, the scripts use `grep` filters to clean the output automatically.

---

## Versión en Español

### Descripción del Proyecto
Este proyecto crea una base de datos PostgreSQL para almacenar datos del torneo de la Copa del Mundo de 2014 y 2018, incluyendo equipos, partidos y estadísticas.

### Requisitos Previos
- PostgreSQL instalado
- Acceso a la terminal `psql`
- Conocimientos básicos de SQL y scripting en Bash

### Configuración Paso a Paso

#### 1. Crear la Base de Datos
Conéctate a PostgreSQL:
```bash
psql --username=freecodecamp --dbname=postgres
```

Dentro del prompt de PostgreSQL, ejecuta:
```sql
CREATE DATABASE worldcup;
\c worldcup

CREATE TABLE teams (
  team_id SERIAL PRIMARY KEY,
  name VARCHAR UNIQUE NOT NULL
);

CREATE TABLE games (
  game_id SERIAL PRIMARY KEY,
  year INT NOT NULL,
  round VARCHAR NOT NULL,
  winner_id INT REFERENCES teams(team_id) NOT NULL,
  opponent_id INT REFERENCES teams(team_id) NOT NULL,
  winner_goals INT NOT NULL,
  opponent_goals INT NOT NULL
);

\q
```

#### 2. Establecer Permisos de Archivos
Haz los scripts ejecutables:
```bash
chmod +x insert_data.sh queries.sh
```

#### 3. Insertar Datos
Ejecuta el script de inserción:
```bash
./insert_data.sh
```

Esto hará:
- Limpiar datos existentes
- Insertar 24 equipos únicos
- Insertar 32 registros de partidos

#### 4. Ejecutar Consultas
Ejecuta el script de consultas:
```bash
./queries.sh
```

#### 5. Crear Volcado de Base de Datos
Genera el archivo de volcado SQL:
```bash
pg_dump -cC --inserts -U freecodecamp worldcup > worldcup.sql
```

### Resultados Esperados
- **Total de goles de equipos ganadores:** 68
- **Total de goles combinados:** 90
- **Promedio de goles (equipos ganadores):** 2.13
- **Máximo de goles en un partido:** 7
- **Campeón 2018:** Francia
- **Campeón 2014:** Alemania

### Archivos Incluidos
- `games.csv` - Archivo de datos con información de partidos
- `insert_data.sh` - Script para poblar la base de datos
- `queries.sh` - Script con consultas predefinidas
- `worldcup.sql` - Archivo de volcado de la base de datos

### Solución de Problemas
Si encuentras errores de "Border style is 2", los scripts usan filtros `grep` para limpiar la salida automáticamente.

---

## License
This project is part of the freeCodeCamp Relational Database Certification.

## Author
Created as part of the freeCodeCamp curriculum.
