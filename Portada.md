# [Plataforma de Contratación del Sector Público](https://contrataciondelestado.es/wps/portal/plataforma)

![Logo Plataforma Contratación del Estado](img/logoPLACE.PNG "Plataforma de Contratación Electrónica")

## Mapa Web

1. Representación visual, sólo orientativa (Abril 2023).  
2. El mapa web no dispone de enlaces web, de momento...  

```mermaid
---
title: "Mapa Web: Plataforma de Contratación del Sector Público"
---
mindmap
MAPA((MAPA
WEB))
    Inicio["Inicio"]
    %% click Inicio href "a" "a" _blank
    Publicaciones
      Licitaciones
      Búsqueda
      Detalle
    Perfil Contratante
      Lista Perfiles
    Empresas
    Organismos Públicos
    Verificar CSV
    Información
      Información
      Acceso a la Plataforma
      Estadísticas
      Normativa
      Interacción Sistémica (B2B)
        Servicios web perfil del contratante
        Agregación de Licitaciones
      CODICE
      Enlaces de Interés
      Guías de ayuda
      Preguntas Frecuentes
    Contacto
    Buscador
    Datos abiertos
  Registro
    Inicio
    Licitaciones
    Licitaciones
    Perfil Contratante
    Empresas
    Perfil Contratante
    Organismos Públicos
    Información
    Buscador
  Recordar Contraseña
  Información de la Plataforma
    Inicio
    Aviso Legal
    Protección de datos
    Guía de Navegación
    Mapa web
    RSS
    Accesibilidad
  Advertencia acceso a comunicación
  Cambiar contraseña
  Historico Noticias
    Inicio
    Licitaciones
    Perfil Contratante
    Empresas
    Organismos Públicos
    Información
    Buscador
```

----

```mermaid
---
title: "Flowchart: Plataforma de Contratación del Sector Público"
---
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%

flowchart TB
    subgraph "Primer nivel (*)"
        
        Inicio([fa:fa-spinner Inicio]) --> Licitaciones["Licitaciones"]
        Inicio --> Publicaciones["Publicaciones"]
        Inicio --> PerfilContratante["Perfil contratante"]
        Inicio --> Empresas["Empresas"]
        Inicio --> OrganismosPúblicos["Organismos públicos"]

        %% click Licitaciones callback "Tooltip for a callback 0"
        %% click Publicaciones "https://www.github.com" "This is a tooltip for a link 1"
        %% click PerfilContratante call callback() "Tooltip for a callback 2"
        %% click Empresas href "https://www.github.com" "Tooltip Empresas"
    end

    subgraph "Licitaciones"
        direction TB
        Licitaciones --> ContratosMenores["Contratos menores"]
        %% click ContratosMenores href "a" "a" _blank
        Licitaciones --> EncargosAMediosPropios["Encargos a\nmedios propios"]
        %% click EncargosAMediosPropios href "a" "a" _blank
        Licitaciones --> ConsultasDeMercado["Consultas\nde mercado"]
        %% click ConsultasDeMercado href "a" "a" _blank
    end

```

<sub>* Por terminar.</sub>

----

| [![Licitaciones][IconoLicitaciones]](https://contrataciondelestado.es/wps/portal/licRecientes "Licitaciones") | [![Buscar publicaciones][IconoPublicaciones]](https://contrataciondelestado.es/wps/portal/licitaciones "Buscar publicaciones") | [![Perfil contratante][PerfilContratante]](https://contrataciondelestado.es/wps/portal/perfilContratante "Perfil contratante") | [![Empresas][IconoEmpresas]](https://contrataciondelestado.es/wps/portal/empresas "Empresas") | [![Organismos públicos][IconoOrganismosPúblicos]](https://contrataciondelestado.es/wps/portal/organismosPublicos "Organismos públicos") |
|:--------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Últimas licitaciones publicadas                                                                               |                                                      Buscar publicaciones                                                      |                                            Perfiles de contratante en la plataform                                             |                                     Acceso para empresas                                      |                                               Acceso para usuarios de Organismos Públicos                                               |



----

Actualidad de la Plataforma

Noticias

- 03/02/2023  
  [Aprobación de la Estrategia Nacional de Contratación Pública](https://contrataciondelestado.es/wps/portal/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dBISEvZ0FBIS9nQSEh/pw/Z7_BS88AB1A0GKF70A6DINF1H30G3/ren/p=CTX=QCPPLACE_esQCPNoticiasQCASiteQCPNoticiasQCPAprobacionQCAdeQCAlaQCAENCP/-/)
- 01/02/2023  
  [INFORME ANUAL DE SUPERVISIÓN DE LA CONTRATACIÓN PÚBLICA 2022.](https://contrataciondelestado.es/wps/portal/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dBISEvZ0FBIS9nQSEh/pw/Z7_BS88AB1A0GKF70A6DINF1H30G3/ren/p=CTX=QCPPLACE_esQCPNoticiasQCASiteQCPNoticiasQCPINFORMEQCAANUALQCADEQCASUPERVISION/-/)

[Ver más noticias](https://contrataciondelestado.es/wps/portal/plataforma?1dmy&mapping=historicoNoticias&pswid=Z7_BS88AB1A0GKF70A6DINF1H30G3&urile=wcm%3apath%3a/PLACE_es/Noticias+Site/Noticias/Default+page)

----

Bienvenido a la Plataforma de Contratación del Sector Público

La Plataforma de Contratación del Sector Público permite consultar las licitaciones publicadas en los [Perfiles del contratante](https://contrataciondelestado.es/wps/portal/perfilContratante) alojados en la misma, y también las de otros organismos públicos que utilizan otras plataformas de contratación pero que publican las convocatorias de licitaciones y sus resultados mediante mecanismos de agregación. Puede consultar estas licitaciones en el área [Licitaciones](https://contrataciondelestado.es/wps/portal/licitaciones)

Perfiles del contratante alojados en la Plataforma de Contratación del Sector Público

> **Sector Público Estatal**
>
> - [Administración General del Estado](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=EroLLQARq%2BQ%3D)
> - [Mutuas de Accidentes de Trabajo Colaboradoras de la Seguridad Social](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=XDhvjSgXtvo%3D)
> - [Entidades dependientes de la Administración General del Estado](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=1oK%2F2S1YimI%3D)
>
> **Comunidades Autónomas**
>
> ![Junta de Comunidades de Castilla-La Mancha y sus entidades dependientes](https://contrataciondelestado.es/CastillaLaMancha.png)
>
> [Junta de Comunidades de Castilla-La Mancha](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=LDBcXcyF1ig%3D "Perfiles del contratante de la Junta de Comunidades de Castilla-La Mancha") y [sus entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=V6h1ZYiBfwk%3D "Perfiles del contratante de las entidades dependientes de la Junta de Castilla La Mancha")
>
> ![Generalitat Valenciana y sus entidades dependientes](https://contrataciondelestado.es/Generalitat%20Valenciana.png)
>
> [Generalitat Valenciana](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=wCO80v0tX3o%3D "Perfiles del contratante de la Generalitat Valenciana") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=JXo%2FkY3LtFw%3D "Perfiles del contratante de las entidades dependientes de la Generalitat Valenciana")
>
> ![Govern de Illes Balears y sus entidades dependientes](https://contrataciondelestado.es/IllesBalears.png)
>
> [Govern de Illes Balears](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=JDSioaCnthE%3D "Perfiles del contratante del Govern de Illes Balears") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=ygNgV1trvTo%3D "Perfiles del contratante de las entidades dependientes del Govern de Illes Balears")
>
> ![Junta de Extremadura y sus entidades dependientes](https://contrataciondelestado.es/JuntaExtremadura.png)
>
> [Junta de Extremadura](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=FSidvwh4%2FcM%3D "Perfiles del contratante de la Junta de Extremadura") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=5aGFYDNcoi0%3D)
>
> ![Gobierno de Cantabria y sus entidades dependientes](https://contrataciondelestado.es/Gobierno%20de%20Cantabria.png)
>
> [Gobierno de Cantabria](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=4dtMb%2F3ZBks%3D "Perfiles del contratante del Gobierno de Cantabria") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=dGsIFPXV4l4%3D)
>
> ![Gobierno de Aragón y sus entidades dependientes](https://contrataciondelestado.es/Aragon.png)
>
> [Gobierno de Aragón](https://contrataciondelestado.es/wps/poc?uri=deeplink:perfilContratante&ubicacionOrganica=Brm%2B%2FGmVKiw%3D "Perfiles del contratante del Gobierno de Aragon") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink:perfilContratante&ubicacionOrganica=%2FdANpHqccZA%3D "Perfiles del contratante de las entidades dependientes gobierno aragon")
>
> ![Ciudad Autónoma de Melilla](https://contrataciondelestado.es/Melilla.png)
>
> [Ciudad Autónoma de Melilla](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=Egiu7vUOsJk%3D "Perfiles del contratante de la Ciudad Autónoma de Melilla")
>
> ![Junta de Castilla y León y sus entidades dependientes](https://contrataciondelestado.es/CastillaYLeon.png)
>
> [Junta de Castilla y León](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=jxrscVw7vVI%3D "Perfiles del contratante de la Junta de Castilla y León") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=slz7I%2FpYK%2Fg%3D "Perfiles del contratante de las entidades dependientes gobierno aragon")
>
> ![Gobierno de Canarias y sus entidades dependientes](https://contrataciondelestado.es/Canarias.png)
>
> [Gobierno de Canarias](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=U%2FQDxLM1ow4%3D "Perfiles del contratante del Gobierno Canarias") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=TM5f4SoTyKI%3D "Perfiles del contratante de las entidades dependientes Canarias")
>
> ![Ciudad Autónoma de Ceuta y sus entidades dependientes](https://contrataciondelestado.es/Ceuta.png)
>
> [Ciudad Autónoma de Ceuta](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=r7g%2Bh9SVC5Q%3D "Perfiles del contratante de Ceuta") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=yCfEHxY5iy4%3D "Perfiles del contratante de las entidades dependientes Ceuta")
>
> ![Región de Murcia y sus entidades dependientes](https://contrataciondelestado.es/Murcia.png)
>
> [Región de Murcia](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=22naiutb2X8%3D "Perfiles del contratante de la Región de Murcia") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=rNQMGaRU7r4%3D "Perfiles del contratante de las entidades dependientes Murcia")
>
> ![Principado de Asturias y sus entidades dependientes](https://contrataciondelestado.es/PrincipadoDeAsturias.png)
>
> [Principado de Asturias](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=2MxwuNf2FnQ%3D "Perfiles del contratante del Principado de Asturias") y sus [entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=Gaf9uhBvU6Q%3D "Perfiles del contratante de las entidades dependientes Principado de Asturias")
>
> **Entidades Locales**
>
> - [Perfiles del contratante de entidades locales dados de alta en la Plataforma](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=p4hnNYu1BPo%3D "Perfiles del contratante de entidades locales dados de alta en la Plataforma")
> - [Entidades dependientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=egDzd7D75FI%3D "Perfiles del contratante de entidades locales dados de alta en la Plataforma")
>
> **Otros**
>
> - [Instituciones públicas independientes](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=sMJTo5nN0x8%3D "Perfiles del contratante de instituciones independientes")
> - [Universidades](https://contrataciondelestado.es/wps/poc?uri=deeplink%3AperfilContratante&ubicacionOrganica=zrYMEHs%2BUUE%3D "Perfiles del contratante de universidades en la Plataforma de Contratación del Sector Público")
>
> * * *
>
> Plataformas de Comunidades y Ciudades Autónomas conectadas con la Plataforma de Contratación del Sector Público
>
> ![Plataforma de Contratación de la Generalitat de Cataluña](https://contrataciondelestado.es/GenCat.png)
>
> [Plataforma de Contratación de la Generalitat de Cataluña](https://contractaciopublica.cat/ "Plataforma de contratación de la Generalitat de Cataluña")
>
> ![Plataforma de Contratación del Gobierno Vasco](https://contrataciondelestado.es/Euskadi.png)
>
> [Plataforma de Contratación del Gobierno Vasco](http://www.contratacion.euskadi.eus/w32-1083/es/v79aWar/comunJSP/v79aBusquedaPoderAdj.do "Plataforma de Contratación del Gobierno Vasco")
>
> ![Plataforma de Contratación de La Rioja](https://contrataciondelestado.es/LaRioja.gif)
>
> [Plataforma de Contratación de La Rioja](http://www.larioja.org/contratacion-publica/es "Plataforma de Contratación de La Rioja")
>
> ![Plataforma de Contratación de la Comunidad de Madrid](https://contrataciondelestado.es/ComunidadMadrid.png)
>
> [Plataforma de Contratación de la Comunidad de Madrid](http://www.madrid.org/cs/Satellite?language=es&pagename=PortalContratacion%2FPage%2FPCON_home "Plataforma de Contratación de la Comunidad de Madrid")
>
> ![Plataforma de Contratos Públicos de Galicia](https://contrataciondelestado.es/Galicia.png)
>
> [Plataforma de Contratos Públicos de Galicia](https://www.contratosdegalicia.gal/ "Plataforma de Contratos Públicos de Galicia")
>
> ![Plataforma de Contratación de la Junta de Andalucía](https://contrataciondelestado.es/Andalucia.png)
>
> [Plataforma de Contratación de la Junta de Andalucía](http://www.juntadeandalucia.es/temas/contratacion-publica.html "Plataforma de Contratación de la Junta de Andalucía")
>
> ![Plataforma de Contratación del Gobierno de Navarra](https://contrataciondelestado.es/Navarra.png)
>
> [Plataforma de Contratación del Gobierno de Navarra](https://www.navarra.es/home_es/Servicios/PortalContratacion/ "Plataforma de Contratación del Gobierno de Navarra")
>
> * * *
>
> Además, las empresas pueden **registrarse** y acceder nuestros **servicios gratuitos y personalizados** a través del área [Empresas](https://contrataciondelestado.es/wps/portal/empresas)
>
> * * *
>
> La plataforma pone a disposición de los órganos de contratación multitud de servicios que les facilitan realizar la contratación de forma electrónica. Los usuarios de los órganos de contratación del Sector Público pueden acceder a estos servicios a través del área [Organismos Públicos](https://contrataciondelestado.es/wps/portal/perfilContratante)
>
> * * *
>
> Hemos detectado que utiliza el navegador Google Chrome. En algunos casos este navegador muestra alertas de seguridad al acceder a los portales y sedes electrónicas de la Administración General del Estado. Para hacer que desaparezcan estos mensajes de alerta siga estas [instrucciones](https://contrataciondelestado.es/wps/wcm/connect/9893ccbc-c3b7-47bc-a90e-bc5cbee603c6/AvisoCertificadoNoSeguro.pdf?MOD=AJPERES&attachment=true&id=1674831923163)
>
> if (navigator.userAgent.indexOf("Chrome") != -1) { document.getElementById("mensajeNavegador").style.display = "block"; } else if (navigator.userAgent.indexOf("Opera") != -1) { document.getElementById("mensajeNavegador").style.display = "none"; } else if (navigator.userAgent.indexOf("Firefox") != -1) { document.getElementById("mensajeNavegador").style.display = "none"; } else if ((navigator.userAgent.indexOf("MSIE") != -1) || (!!document.documentMode == true)) //IF IE > 10 { document.getElementById("mensajeNavegador").style.display = "none"; } else { document.getElementById("mensajeNavegador").style.display = "none"; }
>
> place\_es/Navegacion Site/Acceso Rapido/Contenido HTML a editar Contenido HTML a editar
>
> /\* (provisional) Activa el filtro de eventos de teclado de la DGPE \*/ applyModKeyBoardEvents="apply"; /\* Activa el filtro de eventos de teclado de la DGPE \*/ if ( applyModKeyBoardEvents == "selectedPages" ) { applyModKeyBoardEvents="apply"; console.log("-applyModKeyBoardEvents="+applyModKeyBoardEvents); }
>
> place\_es/Navegacion Site/Acceso Rapido/Contenido HTML a editar Contenido HTML a editar
>
> #footerBanner { height: 120px; float: left; width: 100%; border-bottom: solid 0.2em #333333; }
>
> - [Inicio](https://contrataciondelestado.es/wps/portal/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dJQSEvUUt3QS80SmtFL1o2X0JTODhBQjFBMDAzVTgwQTZRUUM5RDAyMDkz/)
> - [Aviso Legal](https://contrataciondelestado.es/wps/portal/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dJQSEvUUt3QS80SmtFL1o2X0FWRVFBSTkzME8xS0MwMkJOMFNHTUgzMFEz/)
> - [Protección de datos](https://contrataciondelestado.es/wps/portal/info/ProteccionDeDatos/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dJQSEvUUt3QS80SmtFL1o2X0JTODhBQjFBMDBVOEUwQTRSN0owQ0MzMEYx/)
> - [Guía de Navegación](https://contrataciondelestado.es/wps/portal/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dJQSEvUUt3QS80SmtFL1o2X0cwNjRDSTkzMEdNRkEwSTRJVDE3TkgyMDA2/)
> - [Mapa web](https://contrataciondelestado.es/wps/portal/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dJQSEvUUt3QS80SmtFL1o2X0FWRVFBSTkzMDBOUkQwMlI0VkhQVE0yMEg1/)
> - [Accesibilidad](https://contrataciondelestado.es/wps/portal/info/Accesibilidad/!ut/p/b1/04_Sj9Q1NDEzMzA0MzI004_Qj8pLLMtMTyzJzM9LzAHxo8zinYItLBydDB0NDIxDLQwczQIDnS1dDIwMLI2BCiKBCgxwAEcDQvrD9aPASkyNnU3CvMICzII93Q0MPD3cXHxCDU0N3I3MoArwWOHnkZ-bqp8blWPpqeuoCAA4JZAF/dl4/d5/L2dJQSEvUUt3QS80SmtFL1o2X0JTODhBQjFBMDBSTzAwSURRSU5RTlYzR0Uw/)
>
> ![](https://contrataciondelestado.es/TemaPlaceNuevo/themes/html/TemaPlaceNuevo/administracionElectronica.png)
>
> wpsFLY\_clearStateCookie();
>
> Su navegador no permite scripts o están desactivados
>
> /\* \* I190531\_010 - PLACE PRO: Estudio sobre posible causa de peticiones repetidas \* P190607\_001 - PLACE PRO: Problema correctivo para solucionar peticiones repetidas. \* \* Aplicar este script a todas las paginas que contengan "<hx:scriptCollector>" \* Incluido en Default.jsp \* ... \* \* </body> \*/ /\* event.eventPhase 0. NONE 1. CAPTURING\_PHASE - The event flow is in capturing phase 2. AT\_TARGET - The event flow is in target phase, i.e. it is being evaluated at the event target 3. BUBBLING\_PHASE - The event flow is in bubbling phase \*/ var ctrlsTratados = ""; var forms\_list = document.forms; var elements\_list = document.getElementsByName("dgpeModKeyBoardEvents"); // Es necesaria la pulsacion de una tecla para activar el <enter> var allowEnter = false; console.log("-allowEnter="+allowEnter); /\* \* keyEventListener \* Implementa el comportamiento de onkeydown, onkeypress, onkeyup \* Solo estamos tratando el <enter> \[chr(13)\] \*/ function keyEventListener(evt) { var charCode; if ((typeof evt)=="undefined") return false; charCode = (evt.which) ? evt.which : evt.keyCode; console.log("{"+evt.type+" "+charCode+" "+evt.repeat+" "+evt.currentTarget+" "+evt.target+"}"); if (charCode == "13" && evt.type == "keydown"){ console.log("-"+evt.type+"\["+charCode+"\](return true)"); return true; } else if(charCode == "13" && evt.type == "keypress"){ if(allowEnter == true) { allowEnter = false; console.log("-allowEnter="+allowEnter); console.log("-"+evt.type+"\["+charCode+"\](return true)"); return true; } else { console.log("-"+evt.type+"\["+charCode+"\](return false)"); return false; } } /\*else if(charCode == "13" && evt.type == "keyup"){ allowEnter = true; console.log("-allowEnter=true"); }\*/ allowEnter = true; console.log("-allowEnter="+allowEnter); console.log("-"+evt.type+"\["+charCode+"\](return true)"); return true; } // Registramos el tratamiento previo de onkeydown, onkeypress, onkeyup en los elementos tratados function registrarControl(ctrlTratado) { ctrlsTratados += "{\[localName: " + ctrlTratado.localName + "\]"; ctrlsTratados += "\[name: " + ctrlTratado.getAttribute("name") + "\]"; ctrlsTratados += "\[id: " + ctrlTratado.getAttribute("id") + "\]"; ctrlsTratados += "\[onkeydown: " + ctrlTratado.getAttribute("onkeydown") + "\]"; ctrlsTratados += "\[onkeypress: " + ctrlTratado.getAttribute("onkeypress") + "\]"; ctrlsTratados += "\[onkeyup: " + ctrlTratado.getAttribute("onkeyup") + "\]}"; } /\* \* Cuando applyModKeyBoardEvents es "apply", se modifica el comportamiento por defecto \* de los eventos onkeydown, onkeypress y onkeyup en los elementos <form ... ; <... name="dgpeModKeyBoardEvents" \*/ if (applyModKeyBoardEvents == "apply") { // Elementos <form ... for (var i = 0; i < forms\_list.length; i++) { var node = forms\_list\[i\]; registrarControl(node); if (node.onkeydown == null) { node.onkeydown = function(event) {return keyEventListener(event)}; } if (node.onkeypress == null) { node.onkeypress = function(event) {return keyEventListener(event)}; } if (node.onkeyup == null) { node.onkeyup = function(event) {return keyEventListener(event)}; } } // Elementos <... name="dgpeModKeyBoardEvents" for (var i = 0; i < elements\_list.length; i++) { var node = elements\_list\[i\]; registrarControl(node); if (node.onkeydown == null) { node.onkeydown = function(event) {return keyEventListener(event)}; } if (node.onkeypress == null) { node.onkeypress = function(event) {return keyEventListener(event)}; } if (node.onkeyup == null) { node.onkeyup = function(event) {return keyEventListener(event)}; } } } /\* \* Añadimos una etiqueta oculta con los elementos a los que hemos modificado \* el comportamiento de onkeydown, onkeypress y onkeyup \*/ var myLabel = document.createElement("label"); var myText = document.createTextNode(ctrlsTratados); myLabel.style.visibility = "hidden"; myLabel.appendChild(myText); document.body.appendChild(myLabel);
>
> Su navegador no permite scripts o están desactivados
>
> {\[localName: form\]\[name: LoginForm\]\[id: null\]\[onkeydown: null\]\[onkeypress: null\]\[onkeyup: null\]}{\[localName: form\]\[name: viewns\_Z7\_BS88AB1A0GSM10A6E3652010S2\_:form1\]\[id: viewns\_Z7\_BS88AB1A0GSM10A6E3652010S2\_:form1\]\[onkeydown: null\]\[onkeypress: null\]\[onkeyup: null\]}{\[localName: div\]\[name: dgpeModKeyBoardEvents\]\[id: null\]\[onkeydown: null\]\[onkeypress: null\]\[onkeyup: null\]}

[IconoLicitaciones]:data:image/png;base64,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
[IconoPublicaciones]:data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEsAAABLCAYAAAA4TnrqAAAONElEQVR4Xu1cC5QUxRV91bPLVxERP5AY4wfkJ/uFiEZRiR5zIprE+IsaYxK6Z1dWhBCMRj3ETzRqgvx3SVSOHxRUEjWJ8XgkoJJE7Z5dQEA0hkQjCH4QEBB2Zjr3dfdMd89nt3+zDDmpc/YwzFS9enXrvapX770qQV1dGtceRal9JxHpx5OeHkpCDMbnI0mno4lERT47epIEvYfftpCuv0VCWo/P71Cs2xqaN/yDrmRflLwzXRcUbx2Kfi4BOCdj4CMBzFGh+xX0AeisBnh/B63F1FyzHsDroel2QKB0YMVXHUF6ajxR+goM6lTwUFmUDyG2og6kRP8YA/4U9fZBiroD2L743J90cSR+O7yDcbSj7koi6RESsWepuWprKUCLHqx42xdITzZhgFdigANdTAuRxv/fwV8rwHiBpNg/oFLb8f+tVNn7I5o9aG/eIKdv7EEf7+hP7QArnewLMAeB7tmgX41/TygAymYA9xA0ejY1V78fJWjRgdX0dh/au2MyGJ0EIA7NYTIBdXkeavgCDey5kqYP3xd6EE1vd6fkztMoBeAEnYc+h+VMzDZI60zq3mcGJmFH6P5AIBqw4tr3Ka3fAnrHOpjaDSn4HbpYQONqVtLFIhUFwwVpyGovTMYYSNoE/J0PkHo66m0kSdxKzXULw/YfDixWuXRqJhi80GYEi6yghSTRfTS/bnVYBn23j7fVQF0nod1V7rbiKaj9pDCqGRwsJfEdqNUcMITF1ypCPAt1+BktqF/je5BRN5DVWpC8E3/nOEhvgQROpJbaJ4N0FwysuDYNavdLB0hbIU3XRyHqQQbRYZu4pkAt73Sto5JgXu/225d/sGRtNtRuokuaKkQTza39t9/Ou6y+rA7B+jkXgJ3lWC7m0IK6Jj88eAfLMC4Tj6PDi22g6NfUUv9jPx3ut7qyWgnA7gP/jY6JXkLNtZd6NWa9g6WoiyDOl9kdSddC9yFlB1iRtZ9AM2wVFPQYJvy7XkbhDSxZnQdiDY4ZuZJa6h7x0kFZ1pHVH4Gv3zh4m49NyZa4Ikx3Dpassprd65CoqyBRD5UlCH6YimsTsEktcDSZCsB+1RGJjsFStPHQ8Wcci+JELIpz/fBU1nWVxBSYPzZAQpwPjXm2GM/FwWpYfSil2jdkD7BCzASh68p68EGYU7QFEAhY/lzEhxSrPJHmj9xWiFRxsGTtaePoYNCg5VgEzwzCS9m3WaLH6MXEKwDsZAuwZ6A9F3gHS1Z5d3jUBEp8RjGqoXl18BD8j5ZGbSgl9QRG18Ma4eVYvxbljjZfshrXHkSpz98B0kcYlSXph7BFHogUpgZtJKXFWEjucaDbLUtb0KeYnFcplV4BZtl103VF0WSMucUSkK0U63E8PLGfORnIB0tJ3IRF7zar0UtYpzCoCAobhZJ0KaXT14Aa3MrUqwOq7JN6Gt6C+V16GJdV9rp+xRy7dDN2/duLg8XezXTyn5jx3kalithomlfzemioZJUPs3yWhMPOZ2Gre0C/G2j6sZ/7bOm/uqx+FY1eNhuKXSRVHOf0urolS1b5lP5TS6oehVRd4b/HnBayejO+uTUcHbGCuouLaHbth+HoeGgta/BIZF1Od2E5uCHTygZr8tp+tHvPRhxp+hiLupBOQhDgXx7IF6+iJH4Blc525qooBGjrL6KvNnz/GaXpGKjeOHxXn+O8s5qJTVRBY0u+0VzTNpiSyTaDB0E7qFfPY2nG8E8MWcsOwPR2Pmj9fxEQvTwUULLKxyM+JrmLEFgXpLvokJ7L6O4hO10/8ja+rO1oBDri8LFPBnD24m9wK9ZhER4F3naH4q2zxoq2FP18y6gmiaszricbLEVbgQqnmxViZ0KqlndGs+jvvNulCBIDT4VbnKbDhvm5J7qyypvAQvyxE88uQizG8nCpJxpBKynaucDiOaO5ENlNzhwM2xkpegMVJPy6Hk7+moKRFq+dK9qLbt8Rdyr5P1PK6gAw+xxoVbm6lsQ4zPYyr+z4rjd1VW/a2b4aqngc+k/DzhwB9V9vguU2F+7BzE3z3UGmgax+Ex8RqHCJwx2QqJsC0ZTVL6FdK/76Odq/AlU8LRA9r40UdRbAMp2DlhlhgWVJAqMo6OxQsyarfwD5bzh4WkMD66ppuhEzDFYUdSoYv8eNvzQKdpAajKCHVrLKY+CxsCougwCNE3TN+sOofddb1sxxAHQoZq3dA7n8KkYew54Nxo6aKZJ0GU4Ajweil2k0HcvDpgTbf8fYdIRvt7AvHjguuXc748KS/QmCwIM5D+EMhLP+YiG4BAhe4ouos7KifRvry1PZrzgfQeo2rNgp3lc/inobJsFWZUGv4XBvWtulKk4twaYnsF4h1J6eZYIlNUC0mwP3LatsfLIRahZBT2JAFwWm52zosq6Ztnifekoj6L4azo0oTXG6oIV0rSBZRZCUrjV6C7vLKNocSBaf/SywEI1uqVMiGYlhjuirHLR2U2VFDc2tZlUpTXGaEESzIFkab83nmmBV1CJiyztPsJIbJiMxA7vglGDEclo1rDqR0u0wb2DHZ0pMOoPm166IhH4hIo2toyiZes34SYg/Ayw1AQZqoDJI96moChPeBvAcm3M6/mdhs+BQevhi+pw40h2ziKUwuaeAX3MwpSiN2gnok6UZuRTUymrIh9P+QE6jAbWjw23xGsflbHCEWAg1vDqScTS2VmOWHVKPPK5KpB2VMrjLvr3kHg38IzuRPmKwOB3nYID1PAZmqmPQIqu89vEaaBbLPglKztVOab0AZ8bfO757l/pUDqN7q3ZFQr8YEUWFy9lIxtsJsDQ453UkiUWwc8kq++ntY4gQe7EID6U5VRtDDygvyEsvYKd1Jn2E7qIgAUXjZJfzMPOf2mARhfc0cELbvu1slDpzRm/BumV6XoMWNnaTnyMGYDklDamlGwEW+99KW7L+LTdYT2BQdh5DUBYU7QHMhL1O8cbRrbKaZlf9JyhJLBUL0dbOt+JjWWXFCZFIbGdMZQ1TA6wI1yzu2LndZhgJE0qTVTZql7jGJOh+SBWH4EtfFO2vmHxkFRprlrUbEvxPA+tGYTdMhubAFbi0qIkABipHxImeMDKX7dKOHPghOELhrFjiMu3Ng2n7Lg39I+mXd8OsnSWQsKpXQxXfDc2CEc3exymSX8yRiOVYzxrQx5ud9mEeNXhNythV+GjkuTd1WQqBrB6PPmFnYa007CynBR8T9Qg9sV0RvsRbT8UB/ZU8QuzXJvEgJuYxqui+iY4YsdmQZiPbeTv88OAByozf+V934d2VECLT9WYAbh7+S1nyLPgoz4a5jMcTFyJOuNgtHY5KvPiTgFmhMwi4HEAneh67JMbD72b6m0pVzBDe8xZ5Phs6vA6SiIMBMyobVTE7ZE+GM+3bL3U2RtmGOyTbUFAS4J5TUglTVOT0I+uai+F1iNKfVQwCM8yGbDtESgw/v+fShuDJRARPVmIj4pxVdsTZRdAenP5PL5nHVNGeAb+8yRhBnGg9pZ1hoCSGwXemYF06Bao3vHB8kDaDDCdpLKKBhy3NRqLzjztmb3xjTFSMCeUAKMT35Pd60q4tvBE5PKVcMRONicIH3xlgmd/NDOJBGKzpgtahViQ2U4/KDTTzpC0FySgaLk3pD+f/hgBsrOIsml+FfLKIiuGDR14/h/OyPngDLFcySLjoTkS8FiVTDDAhVOREnBZZToTTN+eK7kQdNyw1YPHEldhlC+S1itepb+9xeZFuv/yYxijihvqX8+OGpipGF5H2y1yQ+nHtcqQb5GdMR+Fq6jAizcw6cx26IkQeBKDcNrLKh+uFeaSEWArfnOPylc/OZJWDxBwsLpLr4MyiIcL1t1g1tdS87bObrq9eVMJwQbOlPudmmAf2zDwN5KQhKaVoFg3TcednhYsheuArsiruDCCbrCSmwMie4asfWfsTgPq61aZIfpahijmZfzExBmdFTh0s/+JMGs5wK5Ds0lLP2TjeSkNiLPJZl5uVO8v84zouMwKXtFvqOXXwwCi5EiZ8XMTiFIHN2t9g7402seosp5Qr5WYrC6FgsXRe2yhv4PjSKOk4R+o7MfBbPSe+uc6BeA3AU7YyQ+EW6dJHfvc3/PFVI5B4DNdUNtPQYx58hnHXDQvxMjJhxnq9l7e/x+6rf045J4E3IZB+aeqfzxsW3Cb/7s5cqKN9g9UXR2VcWdbuB1A/sIAKeHfHWOxzboUF2YrLGCcsN5zGbofTAt8Ky6pjzn1DSciwXZwXG8sZjuK8KSpc1+S8DhjyvqENmPsmK9EE7DK/PTBRAtdxbSLOlc4ryxHdZM0gkhs+JzENURZ3nueBgJ7TjjTW86jvSDPRgrfvEQsc0G9SZD6kUoJtPMGCPFRXtFyU6Pa9bVK433Ug3KsRohF+8HWlHGso2kqiCiBhKdHhzs4U/wm8nV8oL8Rl7oshRNutRI386yehRhmyMWuDojVhMu8AWAdlqXXZiyHZNazgWzS4uBS7saTZeF7xM6NWnL3jPNvuh7doMgwXfOXIWjT57aoF9a96HVtk9RpbT6Fk+vrs/W5b7fbjK0fO0RV6P4tD7TpuKEh4bCKtv+z5QBsEteta+9JeXNJKpWU056Cu88m8Mnk/yzmwDl9mw+UpQX9E6vgy6h17KZLURr6MtKMdr7KJr1nZ1kjicBTBiS7l+DKbS8oyb/7R9/D1gDxB4UuZur4WwOHmmPQGcmSQ9J/eRqLXNjp8yDZXAjAv0FPWHUq79x2GfNJ+FJMOxiXOkVAxvPmHazOu6ynZXW4Tkm0eLu83/3JR8fOaJBLFYB1+AulD5rTOL0vuwufeiG/iBUm9P37DSwCOFMl8VT1AX5PMHcj/3ykNsgpbbQ7gF3D/Cz9Vi7mgZxFZAAAAAElFTkSuQmCC
[PerfilContratante]:data:image/png;base64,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
[IconoEmpresas]:data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEsAAABLCAYAAAA4TnrqAAAP40lEQVR4XuVceVxV1RZeVwaRUUAQFBERMFETx8oGKRu00bLB1+TQ4GswMzXTSskBq19qNpn1ckh7DUaDlr5+paWlmZkTKoKiKJMig4ogAsJb36Z9Ofdw7r2He+8RtfUPwz13n7O/s/YavrX2NtWy0DmU4+VnaXtOOa3POEXbsssJf/+SUWr3CRLj/Kiltxv1aOdN18T5UkKEt/j7XIrpXIC1nUFZseMEfb39OOF3V0kCA3dnQku6vXsA4XejxTCwoDGLfy+ieWuOUlZRpdV5uDczNfisWbO6f9XU1H9UXWN7AUQFe9KYAa1p+BXBhmmcy8ECMEkr82gJA6UWCYy7m4mCfNwoKrg5dW3jRZfykuoc5kVxrZtTqJ8HebqbqKKqhvJOVFHG0TO0K/c07co7TXvyKyi7uJKOnz5L1WdryRqAwxiwpNva8PieLlU2l4EFTXrluzx6c02BJkitfN2pd5Q33dc7iK6J9aXIIMcmUlldS4cZsPX7SsWy3pJVToWnqjWBe3ZAKE29tY3LNM0lYC3eWERjl2cLYy0FWgQN6RzuRU/2D6GbuwVQmL+HS980BjtyskrYw/nrjtHeIxUNNA5OYO497Wh4v2Cn7+0UWFhywxdn0TqFNwNILTybUR/WokkDwyixkx9p2SWnn1xjgLV7SymJtfuvQ+UEDVQu0/7sTRcPj3JqaToM1je8BEYsybLQJm8GqXd7b3r5lnBean5Cs861AKRVu05Q8uojtJvtnBI0aNmiYVE0mD2oI+IQWGO/yLawTdCcsAAPeoE1Cd7Ip/nf7syRJ3LRd4rKqmnB+kJ695cCKjhpadNgy+be267Rd2o0WNAm2CiItEu9WJsWPhxFMaHNG/0ARn9hf8EZGsamYuvhcgt7BhsGLWuM6AYLxvvO+ZnmaBtA+Xo1E5o0446254U2WZt4eWUNTfwql5b9UUSnKmrMtgxZwddPdNTtLXWDde3sDAugQv3dafbdETS0T1BjXk6TXQvb9fGmInrxm1wqLuM47e8gF4D9PC5O13PpAgseTwaZ0KjokOY0//5Iuu4SP103OZ8ugvF/bOkhCzumd0naBUtpzAFURKAHLR/VUXi9C1UQYgAwBLdSw/QYfZtgwZDDoEtjjij8K17jV0T7XKg4mZ8boc+oZYcsliQMvq3g1SpYCDh7zNgj4iholH8LN3p7aDu6v++FYaP0vM3//FZI45bnEBwANAxx2LaX4q0GrlbBSmSDLiNzBJtPJobQrDvbGhaNY0mAgIgIdCxn1AOO1jWjP8umhRsKBWAQRPq/WDH4mmAhGYatgiAKv45Tlm+fjHF5RI4YaNr3+fTp5mLxZqHBPSK9CazBkJ4tDckl1YBh5Qx6e59IyKX9QsAKG6aWBmDhyx1eTDUvv6hWnvTjs3FO5VTqm/5+oIymrMijjZmnzG9UfY2/lxt1Ytrm0ataCeCCfdwdVR673wMhecs7+ynveJW4Fsvx4MxuDeKvBmApwwRfTzeaNzSCRl7Zyu4N7V2Al/DFXyX0wa/HaEf2abMmIU3y54fLYK4KWhXCTmTTwTI6Cc7qb22DvezJnz3A9vLWSwMIjsbVgtU06etcwaNBoN1IvJViARaMeofJqeJzLAlw3St4+WnlevCUcL9aBBxs3DPXhQobhxxt0YYiWsAgZRXWuWqMndCuBY3ma4b0CKT7PzpIq1JP0MCu/rTyqRgqO1NDa9NLCQYYvBWibinIGi7v4EOPXR1C13f2I2igK+RkxVm6aZ7lcjyY3M1iRVmApdQqPMTnj0fTwC7+ms+ijOi1LkCeeGO8P328sZhOVdZ5VEz0qhhfwUr0jaoPP+54L9MCLOV4IPa+23mClnKqgvxODVy/aF96hJfqzQy0l4dzCfyXW0toxKJD4nm1tMsMFpZJ4NjtFlq1enSsVaPeOzlNLCd4yXn31Wfw077Lp6lMKyvFj4G/p1cgjbuhNcUzGagWW2Apr4WWfs8aiGwCwCnJRmgzUpeX+EU4GgdCo29k7drMZkCumJK5CWbbZQZL6QFx49XPxAr615pYA2vGqnx6+ds6sILYKAOgp68Nsblc9IKlfBYwpClbjwvgdnBpDbmfNB/QYGj1U4mhNuegNTdo10MLs8y2S+kZzWDBVskqTL+OvrTh+U42TYE9sEAhZ87sSgDenjgClnJM2Julm4qZvzpGaewolHa0TUsPQfY9xktVT7kMBr779DQulFSIW6DoAdsFEWDBdfaYkSb+gbgKYb+9SD18wk7Bf8OQay1DjBPdSh+/lVNcJewEvG9EkHM8PYCCJ0UFSGqbBBYB74IHI9m+Bdh8f6/+74hYHRL0bS91FkALsJR2BhqxY0o8l6Rsu+eAMdsJb9QaWHJJ2NMqfK7UBFfz9Wpv/c6/Inl5hth8rJySSuo2rS7Vg0y5NZxe4dKaAAtaJSvFd/VoSSn/7mh3jp2m7KYDx85oGvjpHJUjNhrDWqdHPv2zWFRm4lp7iVjKCJFOB6ZBj8YPmJtBYCcg0Cpol6mkrLpW6QWXjozSRejZ8oYAC5xX+rQuuubtrM3ScxPTqL/EZbULeum5nOb8dJQmpuRaeEXTz+knaxEzQWCMdyd10ZXaXOxgofrda2aa2SuCTTW9sjKvVqooDGDmjK66EuaLHSx4xfaTUqmgtFookrBZg9/bXwsiDHI1x1Xrx9sOGaQOuwIsGF8EgEPePyA8KyLwg8ld7bINSHhf4DwObAViqp+fi7MbFjR2GWKe3afvoZ05p8WUEX6YEt9Ir0V/FLzQw5w8fvRwe11r2hmwABJe0FtrC+j3zPpoGTf+c3Jnq5T1Fq40v8Zu/Yc9J6mUPbEUhC7wyrbEEbDu+/AAfbGlRAyL7MBEj28RoS/Amn1PhN2bOqtZAGlCSg6By5L3RblfTn7jxEsapCubs8poKlM66/fVUzqSeYB7R64J9+5qsGCeklcdMRt5C7B+GBOru2LTGM1CTocIG71aOSV1nBEElEzSbeGicrxiR50pkGDBZvy2/xTN4IfdwD8lWxHHueUjXCAFz9Unea8IX4wCa9kfxTSCK1syVrMAax8bd709TXrAgi1ZuLGQPmKqBSDJCaNZpK4foi73ROHgg18Lxe+/TuhEJawt07jBY7uC9wKlg2Y1dPpJykjGekaBBY2+8rV0bbBK30rQTXPYAwuGFyIpFfwNIzmWJxzPDWzKSB3L64Y3M0R6ggwCxh6ClAmkH8DQSlGMBguOBB5RU7Oq5ve0ue6VH1oDC0Z7zOd1/D0EadPdTM8gmkeEbk18Rm8zU8wAEv0TyYPb2jQLRoOFsKHt8zu1wToxL0EXS4AJWwMLrvayV/eyhppo4k1hgpK2l2divP5vpDMnXyaa3qbf3oZbJ1vYfXFGg4UcscPkXdpg7U6Kt/n29WiW3Rm68AKjwYJ5GDAnQxuslU/HWKWR1XO0plkuxMLuUI0By+5gGhegBvDEJ4e1wUKBYfyNrXWN+08AC21Kc348Wg8W24paWXl+4LIgWjayg9NggRgsLq8m3+ZuVMMbOOLDW9CasbEWnhZgg9WU1Rm0ML09NNIcTiB4RfXoDHtIHw5a0Rs/sEuARYZhtGbd9u5+USyBiAj+9nf318qAsA9XXDZPusQpsCSDqhwE3g1dyxgb+Z/USjUxBwr400ejuVmjmoYtyhLkonocZUpmNFhdknaL3nuIyA2nrMgVTKl087mvX6qrn8HaMvR4YqsYSxmGYPxZnNOt5SAVlRfwZ0hTlNwSrgEP9uz1odSaNw6g4ImymbLRDIQcvO2x2d3FPYwECxlE24mp4sVBBOug5LPw1vdN76KrOcMaWNaAeO2HI8x/t6cHealjkigIqMGauTpfbCpAZQZLEMVUNVgogaE8ZTRYeCl9ZqWZeXzBZ6mZ0g8faq+rwd4aWJKbVwMBzQILe3fPQIp9eZdIpLU0a+SVwUwV+Qmw+nX0YVtX38IIzUIDB+JBo8FCcI12JGX9UHDwSt4GvQQoodsTa2B1nrpb8OlQWynruASPPTgw8ojih7yfKXZFII1RXrOJG0aWjIiiti096S5u9gVzi54DKagRojdClumMXIYIkhFnQcwcPMACFSHtFqiP1Knxdgk4a2BBY67lQK6gtErYPvS5YlMTPB2KIRCU5MG7Y0lJQcSPvHHyzWFiN9hnW4ppwpc5bORryN1komr2qtHc0YPWJ9lCbhRY6uoOXjwooAZ1Q0zwTSbT7JWLbMVZAAwZO0CBHUQyrO5BxWd4c3gwN3hLbi9CI4pMsJFU78k/LZiHMm40C2bAe7f3sei1Nwqs19m+vviNlboh3q6yIg21Wzc+zmbJ/WINShGuXPV6OqXytj1Ig4o0/qnudUAzPbySNblYwULrN2oCsk9Ls9dB2UUDgNBqhOaQfxpYlzNj8gcXUaRodtHgQ+W+HPQdrBkXa9FHpQTuYtQsdQeNuvvPZuffFRznWCuNXWxgwVb1fyNDbDGWsZXNzj9ojrL7D54Mve8oDqil76y9tI1dP1od53BVqCnEld4QHnDqynz9PaWYsLpbGWwAupXVHXuD3ton+j6xB3nyoLCmwIoQ0YNdxT4iZ7b1IrVBP6nk/nV3K6s9o2zETeH9OspDJ7C+/+TUA+2PTbWPB8VhVI0SOT5zdLMBlON6LpbIDmrMX3cfvFQR5Q4LLEfsK5z/QGSTaJBRN0V4MHLJIUrZVmJOmBu9wwIPp967g6oxbJOW/TJqMkaPCzs1k4u4kjdzeO8OHlS9Kww53iePdOD+c+vBqtETdNX4MCOjlh0WLZUQeECHd4XJh1LvN4TBB5tpq5PZVRMyahxQxaCAlIdnOL3fUD6seicrAMNbsJUOGTVRZ8dFVwwO7FDuyHfZTlb5cOo90liSkwaFa+6ecnZCRn0f+e9M7tOHB5SBpy2Drn4Ou9t+5Rdwg8FMyMlKEEIKL/dmdG+fQHa1ES7bQ2MEUCjDj2duLIXtlNxXiPsYtvteTkKZP+J/CCv68lEqIPf0lNyNAMPWmIjFQCLuyqswR+e4XmvXl71n061ZyoG0TgzBskRL0HNcnXF2w5G9h9bzOWIoVIvQyqRcdviuHmOudQ+HwMJAWmfRoEUohjn2eRyPNVV4gWUGTgo0eTpXkJS7LJrkLBqJOgJXdMYpz+yDLcNhYjjlaDI7gKu59ncuzqZBYPlTWimTmEfPv1OOlGpq7fwsgIbT1rBr4l6uB+JMCFduN4FHw0b0/3LXMjqXD/DmT8lwyuc7b87PUgJm72Q2dP6hcDGI+xUQnwFER20bSm1Yast5G/EeNtzyqAG1nTkvT2ZTPqStM/9wnVymvnxsFHobYnjbSkyoF3Vi8PAT2oeGksrqGpGfolIE24Mz/w7x39lcDQI4KJddsGf+qd+q3tMkJYB6PJytEyUvyNMktSZt1DmliOvQ3YIOZj0bL/W8EFvXOBw6OHrjC/kE3P8D6HV4h5xRiLgAAAAASUVORK5CYII=
[IconoOrganismosPúblicos]:data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEsAAABLCAYAAAA4TnrqAAANg0lEQVR4Xu1cB3gVVRY+j1SS0AKEkoSEFkgQEguuiAICa1lwwW8V/GSVssha1oKigqsGBAQViOAin7oixbUhSHGxF7CzaCiBkISSkALJkkJCekj2/BfmZd5k3su8mftewG/P9/lJkrln7v3n3HPOPeXaGpjIi1RScZb25FTQjvQztCe7gvDzN+llzc5gREwbah/kQwmRQTQ8JoQSIoLEz94kmzfAAihb9p6mzXtKBECyCMCNT2hP4+LbCRA9TR4DCxKz5sdCSvoin44X1Thdh28rW5O/tWp17lf19Y1/qqt3vQF6hPrTzNFdaMqQjh6TOOlgZRbW0NxtebSWgdKSAoyvj41Cg30oumMADegeSPG8pWK7BlJMlwAKa+NH/r42qqqtp7zTtZSeX00puZWUkldJB09UUTYDX1J5lurONpAzACczYHNv7s78/aUKmzSwIEnzPsqjl74s0AWpU4gvXREdRBOvCKVhfUMIkmCGauoahKTuzCijTckltDurggrP1OkC9/CoMEoc212apEkBa80PhfTQe9lUWnXWvn5IUaCfjfqxxNw3vDPdOKAddW/vZwYfl2PySmpp674SenXnKTp0sqqJxLUN9KHlEyNpytUdLb/bEljYclPWZLJla7RmACnIv5WQojk3dqXr+rUhHx29ZHnmOgy+OlRGc1m6k49X8DZ23KbD2ZqumRJtaWuaBguWberaTGH6FQoJaEWX9Qiip8d0463WRugebxO26ccHTtPC7Scp9USlA2hwNd6cHC0sqBkyBdbM97MddBOkqWs7P5rNkgTlCtBamgrL68TWXPlNARWUOuo06LKkCZFuT9FtsCBN0FEgRS9dytIEEe/VKcDtCXh6wOGCaprMquJX3ppqCwodBilzhwyDhe12y6ojdm9b0U3Thnak+ePCLwhpcrbwipp6emJTLr31cyGdqaq3W06cCj68t7dha2kYrOuWpjsAFdbWl5beGkG3Dw515+O02LPQZet+KqQ5H+YKPav4aADs60djDM3LEFiweIqTCYnq1TmAVt3Rg0b2b2PoJRfSQx+nnKbp67Mc9JjRLdksWGplDqDgK228pzddEeX5s5inQIaLAcBwGlAkzIjSdwkWFDkUuqLM4YVv4j0+pFewp9bhNb5b9pbQjHXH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
