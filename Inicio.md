# A Tu Servicio

Sistema para visualización de datos del Sistema Nacional Integrado de Salud desarrollada por [DATA](https://www.datauy.org/) en convenio con la **DGSNIS** del [Ministerio de Salud Pública](http://www.msp.gub.uy/
).

## Requisitos
1. **Postgresql** 
	 - Servidor - [instalación](https://www.postgresql.org/download/linux/ubuntu/)
	 - Instalar libreria de desarrollo `apt-get -y install libpq-dev`
2. **Ruby 2.2.4**
	 - RVM  - [instalación](https://rvm.io/rvm/install) 
	 - `rvm install 2.2.4`
	 - `rvm use 2.2.4`
3. **Bundle** 
	 - `gem install bundler --conservative`


## Instalación

1. `git clone https://github.com/idatosabiertos/ATuServicio.git`
2. `cd ATuServicio`
3. `bundle install`
4. Levantar base de datos (postgres) e insertar datos (2014-2017) `rake db:create db:migrate importer:all[year]` 
5. `bundle exec puma -C config/puma.rb`
6. Navegar a http://localhost:3000


## Diagrama de base de datos   
[/db/schema.rb](https://github.com/idatosabiertos/ATuServicio/blob/develop/db/schema.rb)
![alt text](https://github.com/idatosabiertos/ATuServicio/blob/develop/doc/MEER.jpg "Diagrama de base de datos")

	### Provider
	Esta tabla hace referencia al Proveedor de servicio de salud (Ej: ASSE, Española, Casmu, etc).

	### Sites
	Esta tabla contiene las sucursales de cada proveedor de salud.

	### States
	Esta tabla contiene los departamentos de Uruguay, que corresponden con la ubicación de cada sucursal.

	## Provider Maximus 
	Esta tabla contiene los valores máximos de cada proveedor para poder compararlos en la página de inicio.


## Datos
[Los datos utilizados](https://catalogodatos.gub.uy/dataset/movilidad-regulada-2016) son extraídos anualmente del [catálogo de datos abiertos de Uruguay](https://catalogodatos.gub.uy)

### Archivos CSV

	### estructura.csv
	Datos de estructura de los proveedores. Se usa para importar proveedores (ASSE, Española, Casmu, etc.), se mapean al objeto Provider.

	### sedes.csv
	Datos de sedes (id, dirección, departamento, localildad, nivel, servicios), se mapean al objeto Site.

	### metas.csv
	Metas asistenciales (porcentaje de afiliados, etc.). Datos que se agregan al objeto Provider.

	### precios.csv
	Precios de tickets para medicamentos, consultas, demás. Datos que se agregan al objeto Provider.

	### tiempos_espera.csv
	Tiempos de espera. Datos que se agregan al objeto Provider.

	### satisfaccion_derechos.csv
	Satisfacción de derechos de usuario (conformidad con disponiblidad, evaluación de tiempos de espera, etc.). Datos que se agregan al objeto Provider.

	### rrhh.csv
	Recursos Humanos, cargos de médicos generales, de familia, etc. Datos que se agregan al objeto Provider.

	### solicitud_consultas.csv
	Solicitud de consultas (reserva presencial, telefónica, web). Datos que se agregan al objeto Provider.

### Mapeo CSV - base de datos
En [/config/metadata.yml](https://github.com/idatosabiertos/ATuServicio/blob/master/config/metadata.yml) encontramos el mapeo de las columnas de cada CSV a su tabla correspondiente en la base de datos, en donde por cada archivo se tiene:

   * `title` - Nombre del archivo CSV (Ejemplo: "Estructura", "Metas Asistenciales") 
   * `description` - Nombre de la columna en el CSV
   * `columns` - Nombre de la columna en el objeto (y la BD)
   * `definition` - Los tipos de cada columna (text, boolean, decimal, etc)


### /config/metadata.yml
Definición de los metadatos. Mapea archivos CSV a datos. Las llaves son los nombres de los archivos csv's a importar, y ahí se encuentra la estructura a la que vamos a transformar las cosas:

```ruby
2.2.2 :005 > METADATA.keys
 => [:estructura, :metas, :precios, :sedes, :tiempos_espera,
 :satisfaccion_derechos, :rrhh, :solicitud_consultas]
```


Estos datos se cargan en `config/initializers/metadata.rb` en el array `METADATA`.



## Importando los datos

En el directorio `lib/` del proyecto hay un script `convert.sh` que convierte todos los archivos CSV de su encoding a utf-8 para Ruby. A su vez, hay que fijarse bien el tema de las comas, punto y coma y punto para separadores de columna y decimales.

## Logos

Los logos deben ir en el directorio `app/assets/images/logos` con el siguiente formato de nombre:

```ruby
"#{provider.id}-solo-letras-minusculas.png"
```

Archivos PNG nombre sólo letras (sin acentos ni símbolos) y separado del ID de proveedor (por practicidad).

## Dependencias

Ver COPYRIGHT.md
