![Captura de pantalla 2024-04-19 103124](https://github.com/IncognitoMito/media-tecnica/assets/125398563/71ed5ec3-1b7d-42cf-be65-4304ce97c867)
![Captura de pantalla 2024-04-23 100623](https://github.com/IncognitoMito/media-tecnica/assets/125398563/a9a297c3-bc8c-447d-a3fb-5dfcf84bca16)
![WhatsApp Image 2024-04-26 at 10 17 58 AM](https://github.com/IncognitoMito/media-tecnica/assets/125398563/33d47306-21c0-4a6f-9582-a06eceb05628)
**1.-) **
_ Hay en total 10 clases en el diagrama:_

1.Personas:

Atributos:
Cédula
Nombre
Sexo
Dirección
Contacto
Métodos:
Agregar(): 
Editar(): 
Atencion: 

Atributos:
Surco
Modalidad
Estado
Métodos:
RegistrarAtencion(): 
EditarAtencion(): 

2.Atencionhospitalaria:

Atributos:
RAE (Registro de Atención Especializada)

Métodos:
ActualizarAtencion(): 

3.Especialistas: 

Atributos:
Especialidad
Métodos:
Generarindicadores(): 

3.Paciente: 

Atributos:
Ninguno
Métodos:
Ninguno

4.Indicadores:

Atributos:
TipoDeCategoría
Tipolndicador
Métodos:
Generarindicadores(): 

5.NotaDeEvolución: 

Atributos:
ESAS
Métodos:
Registrar():
Editar(): 
Actualizar(): 

_Relaciones entre clases_


Asociación:

Entre Personas y Atencion: Una persona puede recibir una o más atenciones médicas.
Entre Atencionhospitalaria y Especialistas: Una atención médica hospitalaria puede ser brindada por uno o más especialistas.
Entre Paciente y Atencion: Un paciente puede recibir una o más atenciones médicas.
Entre Indicadores y Atencion: Una atención médica puede tener uno o más indicadores de calidad.
Entre NotaDeEvolución y Atencion: Una atención médica puede tener una o más notas de evolución.

Agregación:

Entre Atencionhospitalaria y Atencion: Una atención médica hospitalaria es un tipo de atención médica.
Entre Indicadores y Atencionhospitalaria: Una atención médica hospitalaria puede tener uno o más indicadores de calidad.
Entre NotaDeEvolución y Atencionhospitalaria: Una atención médica hospitalaria puede tener una o más notas de evolución.

Herencia

El diagrama de UML presenta una relación de herencia entre las clases Atencion y Atencionhospitalaria. Una atención médica hospitalaria es un tipo específico de atención médica, por lo que hereda las características y comportamientos de la clase Atencion.

**2.-) **

![Captura de pantalla 2024-04-29 220333](https://github.com/IncognitoMito/media-tecnica/assets/125398563/f55a7113-f167-4a51-be74-2c8d51782795)

**3.-) **

![Captura de pantalla 2024-04-29 222331](https://github.com/IncognitoMito/media-tecnica/assets/125398563/b69136dc-97cc-4b8c-9ee2-21f7429c699a)


