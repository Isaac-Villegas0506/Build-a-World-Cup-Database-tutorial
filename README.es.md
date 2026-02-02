# Proyecto Base de Datos de la Copa del Mundo

[🇪🇸 Leer en Español](#versión-en-español) | [🇬🇧 Read in English](./README.md)

---

## ⚠️ IMPORTANTE - LEE ESTO PRIMERO

### 📋 **¡Todos los Comandos Están Listos para Copiar y Pegar!**
Cada comando en este tutorial está diseñado para ser **copiado y pegado directamente** en tu terminal. ¡No necesitas modificar nada!

### 🔄 **¿Tienes Problemas? ¡Empieza de Cero!**
Si estás experimentando problemas con un proyecto existente:

1. **Elimina tu base de datos anterior:**
   ```bash
   psql --username=freecodecamp --dbname=postgres -c "DROP DATABASE IF EXISTS worldcup;"
   ```

2. **Elimina los archivos del proyecto anterior:**
   ```bash
   rm -rf games.csv insert_data.sh queries.sh worldcup.sql
   ```

3. **Sigue este tutorial desde el principio** - ¡Todos los comandos están listos para copiar y pegar!

---

## Versión en Español

### Descripción del Proyecto
Este proyecto crea una base de datos PostgreSQL para almacenar datos del torneo de la Copa del Mundo de 2014 y 2018, incluyendo equipos, partidos y estadísticas completas.

### Requisitos Previos
- PostgreSQL instalado
- Acceso a la terminal `psql`
- Conocimientos básicos de SQL y scripting en Bash

---

## Tutorial Completo Paso a Paso

### Paso 1: Crear la Base de Datos

Conéctate a PostgreSQL como usuario `freecodecamp`:
```bash
psql --username=freecodecamp --dbname=postgres
```

Una vez dentro del prompt de PostgreSQL (`postgres=>`), ejecuta los siguientes comandos:

```sql
CREATE DATABASE worldcup;
```

Conéctate a la base de datos recién creada:
```sql
\c worldcup
```

Crea la tabla `teams`:
```sql
CREATE TABLE teams (
  team_id SERIAL PRIMARY KEY,
  name VARCHAR UNIQUE NOT NULL
);
```

Crea la tabla `games`:
```sql
CREATE TABLE games (
  game_id SERIAL PRIMARY KEY,
  year INT NOT NULL,
  round VARCHAR NOT NULL,
  winner_id INT REFERENCES teams(team_id) NOT NULL,
  opponent_id INT REFERENCES teams(team_id) NOT NULL,
  winner_goals INT NOT NULL,
  opponent_goals INT NOT NULL
);
```

Sal de PostgreSQL:
```sql
\q
```

---

### Paso 2: Crear el Archivo de Datos (games.csv)

Crea el archivo `games.csv` con los datos de los partidos:

```bash
cat > games.csv << 'EOF'
year,round,winner,opponent,winner_goals,opponent_goals
2018,Final,France,Croatia,4,2
2018,Third Place,Belgium,England,2,0
2018,Semi-Final,Croatia,England,2,1
2018,Semi-Final,France,Belgium,1,0
2018,Quarter-Final,Croatia,Russia,3,2
2018,Quarter-Final,England,Sweden,2,0
2018,Quarter-Final,Belgium,Brazil,2,1
2018,Quarter-Final,France,Uruguay,2,0
2018,Eighth-Final,England,Colombia,2,1
2018,Eighth-Final,Sweden,Switzerland,1,0
2018,Eighth-Final,Belgium,Japan,3,2
2018,Eighth-Final,Brazil,Mexico,2,0
2018,Eighth-Final,Croatia,Denmark,2,1
2018,Eighth-Final,Russia,Spain,2,1
2018,Eighth-Final,Uruguay,Portugal,2,1
2018,Eighth-Final,France,Argentina,4,3
2014,Final,Germany,Argentina,1,0
2014,Third Place,Netherlands,Brazil,3,0
2014,Semi-Final,Argentina,Netherlands,1,0
2014,Semi-Final,Germany,Brazil,7,1
2014,Quarter-Final,Netherlands,Costa Rica,1,0
2014,Quarter-Final,Argentina,Belgium,1,0
2014,Quarter-Final,Brazil,Colombia,2,1
2014,Quarter-Final,Germany,France,1,0
2014,Eighth-Final,Brazil,Chile,2,1
2014,Eighth-Final,Colombia,Uruguay,2,0
2014,Eighth-Final,Netherlands,Mexico,2,1
2014,Eighth-Final,Costa Rica,Greece,2,1
2014,Eighth-Final,France,Nigeria,2,0
2014,Eighth-Final,Germany,Algeria,2,1
2014,Eighth-Final,Argentina,Switzerland,1,0
2014,Eighth-Final,Belgium,United States,2,1
EOF
```

---

### Paso 3: Crear el Script de Inserción (insert_data.sh)

Crea el archivo `insert_data.sh`:

```bash
cat > insert_data.sh << 'EOF'
#! /bin/bash

if [[ $1 == "test" ]]
then
  PSQL="psql --username=postgres --dbname=worldcuptest -t --no-align -c"
else
  PSQL="psql --username=freecodecamp --dbname=worldcup -t --no-align -c"
fi

echo $($PSQL "TRUNCATE TABLE games, teams")

cat games.csv | while IFS="," read YEAR ROUND WINNER OPPONENT WINNER_GOALS OPPONENT_GOALS
do
  if [[ $YEAR != "year" ]]
  then
    WINNER_ID=$($PSQL "SELECT team_id FROM teams WHERE name='$WINNER'" | grep -E '^[0-9]+$')
    
    if [[ -z $WINNER_ID ]]
    then
      INSERT_WINNER_RESULT=$($PSQL "INSERT INTO teams(name) VALUES('$WINNER')")
      WINNER_ID=$($PSQL "SELECT team_id FROM teams WHERE name='$WINNER'" | grep -E '^[0-9]+$')
    fi

    OPPONENT_ID=$($PSQL "SELECT team_id FROM teams WHERE name='$OPPONENT'" | grep -E '^[0-9]+$')

    if [[ -z $OPPONENT_ID ]]
    then
      INSERT_OPPONENT_RESULT=$($PSQL "INSERT INTO teams(name) VALUES('$OPPONENT')")
      OPPONENT_ID=$($PSQL "SELECT team_id FROM teams WHERE name='$OPPONENT'" | grep -E '^[0-9]+$')
    fi

    INSERT_GAME_RESULT=$($PSQL "INSERT INTO games(year, round, winner_id, opponent_id, winner_goals, opponent_goals) VALUES($YEAR, '$ROUND', $WINNER_ID, $OPPONENT_ID, $WINNER_GOALS, $OPPONENT_GOALS)")
  fi
done
EOF
```

---

### Paso 4: Crear el Script de Consultas (queries.sh)

Crea el archivo `queries.sh`:

```bash
cat > queries.sh << 'EOF'
#! /bin/bash

PSQL="psql --username=freecodecamp --dbname=worldcup -t --no-align -c"

echo -e "\nTotal number of goals in all games from winning teams:"
echo "$($PSQL "SELECT SUM(winner_goals) FROM games" | grep -E '^[0-9]+$')"

echo -e "\nTotal number of goals in all games from both teams combined:"
echo "$($PSQL "SELECT SUM(winner_goals + opponent_goals) FROM games" | grep -E '^[0-9]+$')"

echo -e "\nAverage number of goals in all games from the winning teams:"
echo "$($PSQL "SELECT AVG(winner_goals) FROM games" | grep -E '^[0-9.]+')"

echo -e "\nAverage number of goals in all games from the winning teams rounded to two decimal places:"
echo "$($PSQL "SELECT ROUND(AVG(winner_goals), 2) FROM games" | grep -E '^[0-9.]+')"

echo -e "\nAverage number of goals in all games from both teams:"
echo "$($PSQL "SELECT AVG(winner_goals + opponent_goals) FROM games" | grep -E '^[0-9.]+')"

echo -e "\nMost goals scored in a single game by one team:"
echo "$($PSQL "SELECT MAX(winner_goals) FROM games" | grep -E '^[0-9]+$')"

echo -e "\nNumber of games where the winning team scored more than two goals:"
echo "$($PSQL "SELECT COUNT(*) FROM games WHERE winner_goals > 2" | grep -E '^[0-9]+$')"

echo -e "\nWinner of the 2018 tournament team name:"
echo "$($PSQL "SELECT name FROM teams INNER JOIN games ON teams.team_id = games.winner_id WHERE year = 2018 AND round = 'Final'" | grep -v "Border\|Pager\|^$")"

echo -e "\nList of teams who played in the 2014 'Eighth-Final' round:"
echo "$($PSQL "SELECT DISTINCT(name) FROM teams INNER JOIN games ON teams.team_id = games.winner_id OR teams.team_id = games.opponent_id WHERE year = 2014 AND round = 'Eighth-Final' ORDER BY name" | grep -v "Border\|Pager\|^$")"

echo -e "\nList of unique winning team names in the whole data set:"
echo "$($PSQL "SELECT DISTINCT(name) FROM teams INNER JOIN games ON teams.team_id = games.winner_id ORDER BY name" | grep -v "Border\|Pager\|^$")"

echo -e "\nYear and team name of all the champions:"
echo "$($PSQL "SELECT year, name FROM teams INNER JOIN games ON teams.team_id = games.winner_id WHERE round = 'Final' ORDER BY year" | grep -v "Border\|Pager\|^$")"

echo -e "\nList of teams that start with 'Co':"
echo "$($PSQL "SELECT name FROM teams WHERE name LIKE 'Co%'" | grep -v "Border\|Pager\|^$")"
EOF
```

---

### Paso 5: Dar Permisos de Ejecución

Haz los scripts ejecutables:
```bash
chmod +x insert_data.sh queries.sh
```

---

### Paso 6: Ejecutar el Script de Inserción

Ejecuta el script para poblar la base de datos:
```bash
./insert_data.sh
```

**Resultado esperado:**
- Se limpiarán las tablas existentes
- Se insertarán 24 equipos únicos
- Se insertarán 32 registros de partidos

---

### Paso 7: Ejecutar las Consultas

Ejecuta el script de consultas:
```bash
./queries.sh
```

**Resultados esperados:**
```
Total number of goals in all games from winning teams:
68

Total number of goals in all games from both teams combined:
90

Average number of goals in all games from the winning teams:
2.1250000000000000

Average number of goals in all games from the winning teams rounded to two decimal places:
2.13

Average number of goals in all games from both teams:
2.8125000000000000

Most goals scored in a single game by one team:
7

Number of games where the winning team scored more than two goals:
6

Winner of the 2018 tournament team name:
France

List of teams who played in the 2014 'Eighth-Final' round:
Algeria
Argentina
Belgium
Brazil
Chile
Colombia
Costa Rica
France
Germany
Greece
Mexico
Netherlands
Nigeria
Switzerland
United States
Uruguay

List of unique winning team names in the whole data set:
Argentina
Belgium
Brazil
Colombia
Costa Rica
Croatia
England
France
Germany
Netherlands
Russia
Sweden
Uruguay

Year and team name of all the champions:
2014|Germany
2018|France

List of teams that start with 'Co':
Colombia
Costa Rica
```

---

### Paso 8: Crear el Volcado de la Base de Datos

Genera el archivo de volcado SQL:
```bash
pg_dump -cC --inserts -U freecodecamp worldcup > worldcup.sql
```

Este comando creará un archivo `worldcup.sql` que contiene todos los comandos SQL necesarios para reconstruir la base de datos completa.

---

### Paso 9: Crear Archivo Comprimido (Opcional)

Si deseas crear un archivo comprimido con todos los archivos del proyecto:
```bash
tar -czf worldcup-project.tar.gz worldcup.sql insert_data.sh queries.sh games.csv
```

---

## Archivos del Proyecto

- **`games.csv`** - Archivo de datos con información de 32 partidos
- **`insert_data.sh`** - Script Bash para poblar la base de datos
- **`queries.sh`** - Script Bash con consultas SQL predefinidas
- **`worldcup.sql`** - Volcado completo de la base de datos

---

## Verificación de Datos

Para verificar que los datos se insertaron correctamente:

```bash
psql --username=freecodecamp --dbname=worldcup
```

Dentro de PostgreSQL:
```sql
-- Verificar número de equipos (debe ser 24)
SELECT COUNT(*) FROM teams;

-- Verificar número de partidos (debe ser 32)
SELECT COUNT(*) FROM games;

-- Ver todos los equipos
SELECT * FROM teams ORDER BY name;

-- Salir
\q
```

---

## Solución de Problemas

### Error: "Border style is 2"
Los scripts incluyen filtros `grep` que automáticamente limpian este tipo de salida de formato de PostgreSQL. No es necesario hacer nada adicional.

### Error: "Permission denied"
Asegúrate de haber ejecutado:
```bash
chmod +x insert_data.sh queries.sh
```

### Error: "database does not exist"
Verifica que hayas creado la base de datos `worldcup` siguiendo el Paso 1.

### Los datos no se insertan
Verifica que el archivo `games.csv` esté en el mismo directorio que `insert_data.sh`.

---

## Licencia
Este proyecto es parte de la Certificación de Base de Datos Relacional de freeCodeCamp.

## Autor
Creado como parte del currículo de freeCodeCamp.
