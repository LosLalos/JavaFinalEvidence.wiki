# Clases de la aplicación:
* ## Appointment: Esta clase guarda la información de una cita.
  * ### Métodos:
    * Appointment: Crea una nueva instancia del objeto cita.
    * Return CSV: Devuelve la información del paciente en un formato que pueda ser entendido por la base de datos.


* ## Doctor: Esta clase guarda la información de un doctor.
  * ### Métodos:
    * Doctor: Crea una nueva instancia del objeto doctor.
    * Get Id: Devuelve el identificador del doctor.
    * Return CSV: Devuelve la información del paciente en un formato que pueda ser entendido por la base de datos.


* ## List: Esta clase se encarga de controlar la base de datos de la aplicación. Esta es la que carga y guarda la información dentro de las bases de datos.
  * ### Métodos:
    * List: Crea una nueva instancia del objeto lista.
    * Load: Carga la base de datos.
    * Save: Guarda la base de datos.
    * Add doctor: Añade un doctor a la base de datos.
    * Add patient: Añade un paciente a la base de datos.
    * Add Appointment: Añade una cita a la base de datos.
    * Get Positive Whole Number Input: Maneja la entrada de datos para que el usuario inserte solamente un número entero positivo.
    * Get Alphabetical Input: Maneja la entrada de datos para que el usuario inserte solamente letras.
    * Get String Input: Maneja la entrada de datos para que el usuario inserte cualquier carácter.
    * Get Object Input: Maneja la entrada de datos para que el usuario inserte el identificador de un doctor o paciente que ya existe en la base de datos.


* ## Main: Esta clase se encarga de inicializar la aplicación y de manejar la entrada de datos del usuario.
  * ### Métodos:
    * Main: Inicializa la aplicación.
    * Application: Contine el código que hace que la aplicación funcione.
    * Get User Input: Maneja la entrada de datos para que el usuario inserte una opción del menú valida.

* ## Patient: Esta clase guarda la información de un paciente.
  * ### Métodos:
    * Patient: Crea una nueva instancia del objeto paciente.
    * Get Id: Devuelve el identificador del paciente.
    * Return CSV: Devuelve la información del paciente en un formato que pueda ser entendido por la base de datos.
