# Diagrama de Componentes

![diagrama-contexto](https://github.com/karentarazonaj/Reporte_Incidencias/wiki/documentacion/pruebas_software/semana3/Diagrama_Componentes.jpeg)

# Descripción
Para la vista de arquitectura se elaboró un Diagrama de componentes, usando el patrón de diseño MVC (Módulo-Vista-Controlador). Se usa el controlador y la vista en el nivel de presentación, desde allí se interactúa con los diferentes niveles del modelo (negocio y persistencia). 

En este caso las vistas VistaGhostUsuario y VistaGhostAdmin notifica a los componentes “Controlador”, ControladorKeyApi y ControladorAdminApi los comandos recibidos, el controlador notifica a la vista las propiedades que debe cumplir para presentar datos al usuario; y el controlador también gestiona el acceso al modelo. 
## Glosario
Concepto | Descripción 
-- | -- 
Nivel Presentación | ##pendiente 
Nivel Negocio | ##pendiente  
Nivel Persistencia | ##pendiente