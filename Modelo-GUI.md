## Modelo GUI

![modelo-gui](https://raw.githubusercontent.com/wiki/karentarazonaj/Reporte_Incidencias/documentacion/pruebas_software/semana1/Modelo_GUI.png)


### Descripción de las transiciones del Modelo GUI

| ID Transición| Descripción |
-- | --
1 | Transición   entre las interfaces "ActivityCreateAccount <FIRST>" y   "ActivityDashboard" accionando el botón "Create Account &   Start Publishing"|
2 | Transición   entre las interfaces "ActivityLogin" y   "ActivityDashboard" accionando el botón "Sign In"|
3 | Transición   entre las interfaces "ActivityDashboard" y   "ActivitySignOut" desplegando las acciones de la "profile   picture"|
4 | Transición   entre las interfaces "ActivitySignOut"  y "ActivityLogin" accionando el   botón "Sign Out"|
5 | Transición   entre las interfaces "ActivityDashboard" y   "ActivitySearch" accionando el icono de lupa que se encuentra en el   heater del menú lateral.|
6 | Transición   entre las interfaces "ActivitySearch" y   "ActivityDashboard" haciendo click sobre cualquier parte de la   pagina siempre y cuando este por fuera del campo de search.|
7 | Transición   entre las interfaces "ActivityDashboard" y   "ActivityExplore" accionando la opción "Explore" que se   encuentra en el menu lateral.|
8 | Transición   entre las interfaces "ActivityDashboard" y   "ActivityViewSite" accionando la opción "View Site" que   se encuentra en el menu lateral.|
9 | Transición   entre las interfaces "ActivityViewSite" y   "ActivityDashboard" accionando la opción "Dashboard" que   se encuentra en el menu lateral.|
10 | Transición   entre las interfaces "ActivityViewSite"  y "ActivityExplore" accionando la   opción "Explore" que se encuentra en el menu lateral.|
11 | Transición   entre las interfaces "ActivityExplore" y   "ActivityViewSite" accionando la opción "View Site" que   se encuentra en el menu lateral.|
12 | Transición   entre las interfaces "ActivityExplore" y   "ActivityDashboard" accionando la opción "Dashboard" que   se encuentra en el menu lateral.|
13 | Transición   entre las interfaces "ActivityDashboard" y "ActivityPost"   accionando la opción "Post" que se encuentra en el menu lateral.|
14 | Transición   entre las interfaces "ActivityPost" y "ActivityDashboard"   accionando la opción "Dashboard" que se encuentra en el menu   lateral.|
15 | Transición   entre las interfaces "ActivityDraftsPost" y   "ActivityPost" accionando la opción "Post" que se   encuentra en el menu lateral.|
16 | Transición   entre las interfaces "ActivityPost" y  "ActivityDraftsPost" accionando   la opción "Drafts" que se encuentra en el menu lateral.|
17 | Transición   entre las interfaces "ActivityDraftsPost" y   "ActivitySchedulePost" accionando la opción "Schedule"   que se encuentra en el menu lateral.|
18 | Transición   entre las interfaces "ActivitySchedulePost" y   "ActivityDraftsPost"    accionando la opción "Drafts" que se encuentra en el menu   lateral.|
19 | Transición   entre las interfaces "ActivitySchedulePost" y   "ActivityPublishedPost"    accionando la opción "Published" que se encuentra en el menu   lateral.|
20 | Transición   entre las interfaces "ActivityPublishedPost" y  "ActivitySchedulePost" y  accionando la opción "Schedule"   que se encuentra en el menu lateral.|
21 | Transición   entre las interfaces "ActivityViewPages" y   "ActivityPublishedPost"    accionando la opción "Published" que se encuentra en el menu   lateral.|
22 | Transición   entre las interfaces "ActivitySchedulePost" y  "ActivityViewPages" accionando la   opción "Pages" que se encuentra en el menu lateral.|
23 | Transición   entre las interfaces "ActivityViewPages" y   "ActivityViewTags"    accionando la opción "Tags" que se encuentra en el menu   lateral.|
24 | Transición   entre las interfaces "ActivityViewTags" y   "ActivityViewPages" accionando la opción "Pages" que se   encuentra en el menu lateral.|
25 | Transición   entre las interfaces "ActivityViewTags" y   "ActivityViewMembers" accionando la opción "Members" que   se encuentra en el menu lateral.|
26 | Transición   entre las interfaces "ActivityViewMembers" y   "ActivityViewTags"    accionando la opción "Tags" que se encuentra en el menu   lateral.|
27 | Transición   entre las interfaces "ActivityPost" y  "ActivityEditDraftPost"   accionando el icono de Lapiz llamando "Go to Editor" ubicado frente   a cada borrador de post.|
28 | Transición   entre las interfaces "ActivityEditDraftPost" y   "ActivityPost"  accionando el   botón de "Post" ubicado en la parete superior izquierda.|
29 | Transición   entre las interfaces "ActivityPost" y  "ActivityNewPost" accionando el   botón "New Post"|
30 | Transición   entre las interfaces "ActivityDraftPost" y   "ActivityEditDraftPost" accionando el icono de Lapiz llamando   "Go to Editor" ubicado frente a cada borrador de post.|
31 | Transición   entre las interfaces    "ActivityDraftPost" y    "ActivityNewPost" accionando el botón "New Post"|
32 | Transición   entre las interfaces "ActivitySchedulePost"  y    "ActivityNewPost" accionando el botón "New Post"|
33 | Transición   entre las interfaces "ActivityPublishedPost"  y    "ActivityNewPost" accionando el botón "New Post"|
34 | Transición   entre las interfaces "ActivityNewPost" y   "ActivitySettingsPost" accionando el icono "Settings"   ubicado en la parte superior derecha.|
35 | Transición   entre las interfaces "ActivityEditDraftPost"  y "ActivitySettingsPost"   accionando el icono "Settings" ubicado en la parte superior   derecha.|
36 | Transición   entre las interfaces "ActivityNewPost" y   "ActivityPreviewPost" accionando el botón "Preview"   ubicado en la parte superior derecha.|
37 | Transición   entre las interfaces "ActivityNewPost" y   "ActivityContinueFinalReviewPost" accionando el botón   "Publish" ubicado en la parte superior derecha.|
38 | Transición   entre las interfaces "ActivityEditDraftPost" y   "ActivityPreviewPost" accionando el botón "Preview"   ubicado en la parte superior derecha.|
39 | Transición   entre las interfaces "ActivityPreviewPost" a   "ActivitySettingsPost" accionando el botón "Editor"   ubicado en la parte izquierda derecha.|
40 | Transición   entre las interfaces "ActivityEditDraftPost" y   "ActivityContinueFinalReviewPost" accionando el botón   "Publish" ubicado en la parte superior derecha.|
41 | Transición   entre las interfaces "ActivityContinueFinalReviewPost" y   "ActivityPreviewPost" accionando el botón "Editor"   ubicado en la parte izquierda derecha.|
42 | Transición   entre las interfaces "ActivityReadyPublishPost" y   "ActivityContinueFinalReviewPost" accionando el botón   "Editor" ubicado en la parte izquierda derecha.|
43 | Transición   entre las interfaces "ActivityContinueFinalReviewPost" y  "ActivityReadyPublishPost"   accionando el botón "Continue, final review" ubicado en la parte   inferior izquierda.|
44 | Transición   entre las interfaces    "ActivityReadyPublishPost" y   "ActivityPublishedPost <LAST>" accionando el botón "Publish post" ubicado en   la parte inferior izquierda.|



