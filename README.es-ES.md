

# AmimeWatch

Un bot de [Telegram](https://telegram.org/) para seguir animes.

Versión reescrita de [AmimeWatch](https://github.com/AmanoTeam/AmimeWatch/) en Rust.

## Preparación

### Configuración

Crea un archivo llamado `config.toml` y complétalo con tus datos:

```toml
[telegram]
api_id = 1
api_hash = ""

[bot]
token = ""
prefixes = ["/"]
```

### Base de datos

Crea la base de datos [con](src/database/database.sql) y establece tu URL de MySQL en el entorno de la siguiente manera:

```bash
export DATABASE_URL="mysql://root:toor@localhost:3306/amime"
```

### Registro

```bash
export RUST_LOG=info cargo run
```

## Ejecución

Simplemente ejecuta:

```bash
cargo run --release
```
