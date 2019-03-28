(In progress)

Source: [Vincent Zimmer's blog](http://vzimmer.blogspot.com/2017/10/the-march-of-time.html)

El proyecto de Interfaz Extensible de Firmware (EFI), cuya especificación inicial fue liberada en 1999. En aquel momento, fue diseñado como el medio por el cual arrancar sistemas basados ​​en Itanium. La propuesta inicial para arrancar el Itanium fue SAL (Capa arquitectónica del sistema) Interfaz SAL_PROC, con la encapsulación de los registros del BIOS PC/AT como argumentos y parámetros. Específicamente, la manera de acceder a disco en la propuesta SAL_PROC fue “SAL_PROC (0x13, 0x2, …)”, la cual es correspondiente con la llamada convencional del BIOS PC/AT “int13h”.

Dada la oportunidad de limpiar el interfaz de arranque, se plantearon varias propuestas. Esto incluía, pero no limitaba. Estos incluyen, entre otros, Open Firmware y Computación Avanzada RISC. Al final, sin embargo, EFI prevaleció y su interfaz de arquitectura neutral fue adoptado.
La especificación EFI inicial incluye igualmente Itanium e IA-32. EFI evolucionó desde el interfaz EFI 1.02 en EFI1.10 en 2001. EFI1.10 introduce el modelo de drivers EFI.
Con la llegada de las arquitecturas de 64-bit en IA-32 (por ejemplo, x64) y la necesidad de la industria de tener una especificación de propiedad común, la especificación UEFI 2.0 aparece en 2005. UEFI 2.0 es de largo parecida a EFI 1.0, pero incluye APIs de pila modulares para IPv4 y x64.

# EFI se convierte en UEFI- el foro UEFI

Respecto al foro UEFI, hay varios aspectos sobre como gestiona las especificaciones UEFI y PI. Específicamente, el foro UEFI es responsable de crear ambas especificaciones.
Cuando el foro UEFI se formó por primera vez, una variedad de factores y pasos fueron parte del proceso de creación de la primera especificación:

* Las partes interesadas están de acuerdo en la dirección de EFI.
* El compromiso de la industria impulsa la necesidad de un gobierno más amplio en las especificaciones.
* Intel y Microsoft contribuyen con el material inicial para actualizar la especificación.
* Los componentes de EFI1.10 proveen los borradores iniciales.
* Intel acuerda contribuir con la suite de prueba EFI

Como esto estableció el marco de la especificación material que fue creada, la cual fue usada por la industria, el foro en sí se formó con varios pensamientos en mente:

