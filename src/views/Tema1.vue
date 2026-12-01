<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5
    .titulo-principal.color-secundario
      .titulo-principal__numero
        span 1
      h1 La identidad corporativa
    
    .row.align-items-center.justify-content-center(data-aos="fade-right")
      .col-lg-12.col-md-10.col-12
        img.img-a.img-t(src='@/assets/curso/tema1/img1.png', alt='tema1')(data-aos="zoom-in")


    Separador
    #t_1_1.titulo-segundo.mb-5
      h2 1.1 Antecedentes de la identidad corporativa
    
    .row.justify-content-center
      .col-lg-12
        .bloque-texto-g.fondo-b.p-3.p-sm-4.p-md-5(data-aos="zoom-in")
          .bloque-texto-g__img(
            :style="{'background-image': `url(${require('@/assets/curso/tema1/img2.png')})`}"
          )
          .bloque-texto-g__texto.p-5.mt-4.mb-4
            p.mb-0 En la actualidad, las empresas son cada vez más conscientes de la importancia de incluir dentro de su proceso comercial un manejo adecuado de la identidad corporativa, tanto a nivel de la empresa como de sus productos. Las marcas, que casi desde el nacimiento mismo de los productos, se comenzaron a incorporar como elementos diferenciadores y con altas cargas de rasgos de personalidad, son el inicio del progreso de la identidad corporativa, que ha evolucionado de forma positiva desde sus primeras incorporaciones en los años 50, el perfeccionamiento de la técnica en los años 80, hasta el desarrollo creativo, impactante y con procesos investigativos intensos con que se realiza en la actualidad.


    Separador
    #t_1_2.titulo-segundo.mb-5
      h2 1.2 Concepto de identidad corporativa

    p.mb-4(data-aos="fade-right") El concepto de identidad corporativa puede ser muy diverso, dependiendo del punto de vista del que se plantee; sin embargo, existen ciertos elementos comunes que se deben tener en cuenta para comprenderlo:
    
    .cont_5_1.mb-4
      .row.justify-content-center
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crd_hover_txt
            .crd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img4.png' alt="")
            .crd_hover_txt--body.colt
              h5.mb-3.text-center.text-white Es un diferenciador de la empresa
              p.mt-4.text-white.mb-0.text-center Nada más importante para una compañía que distinguirse de su competencia. La identidad permite que una marca no sea igual a otra y que el consumidor pueda diferenciarlas claramente.
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crd_hover_txt
            .crd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img5.png' alt="")
            .crd_hover_txt--body.colt
              h5.mb-3.text-center.text-white Es más que un logo 
              p.mt-4.text-white.mb-0.text-center La identidad no es solo el diseño gráfico de un logo, va más allá; porque con base en ella, la empresa desarrolla todo su proceso de comunicación, incluye factores como la filosofía, la cultura corporativa y políticas de la empresa.
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crd_hover_txt
            .crd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img6.png' alt="")
            .crd_hover_txt--body.colt
              h5.mb-3.text-center.text-white Debe representar al #[em target]
              p.mt-4.text-white.mb-0.text-center La identidad no solo debe diferenciar un producto, servicio o empresa de su competencia; además, debe tener empatía con el consumidor, representarlo y hacer que se sienta orgulloso de adquirir la marca.

    .cont_5_1.mb-4
      .row.justify-content-center
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crd_hover_txt
            .crd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img7.png' alt="")
            .crd_hover_txt--body.colt
              h5.mb-3.text-center.text-white La identidad corporativa tiene personalidad
              p.mt-4.text-white.mb-0.text-center Cuando una marca se crea, esta debe caracterizarse igual que como se haría con una persona; por lo tanto, es necesario impregnarle una personalidad y preguntarse: si esta marca fuese una persona, ¿cómo hablaría?, ¿qué tipo de música escucharía?, ¿cómo llevaría el pelo?, ¿cómo hablaría?, ¿cómo se vestiría?, etc.
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crd_hover_txt
            .crd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img8.png' alt="")
            .crd_hover_txt--body.colt
              h5.mb-3.text-center.text-white La identidad es lo que se puede ver y palpar
              p.mt-4.text-white.mb-0.text-center Los elementos que conforman la identidad corporativa son todos aquellos que permiten distinguir a una empresa, producto o servicio, a través de los sentidos: logo, colores, tipografía, jingle, eslogan, entre otros.
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crd_hover_txt
            .crd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img9.png' alt="")
            .crd_hover_txt--body.colt
              h5.mb-3.text-center.text-white La identidad no es lo mismo que la imagen corporativa
              p.mt-4.text-white.mb-0.text-center Para conocer en detalle este ítem, se abordará con mayor profundidad en el siguiente tema.
      
    Separador
    #t_1_3.titulo-segundo.mb-5
      h2 1.3 Concepto de imagen corporativa

    .row.justify-content-center
      .col-lg-4.col-md-12.col-12.pe-lg-0.mb-5
        .bg1.p-5
          p.mb-4(data-aos="fade-right") Es común que se confundan la identidad y la imagen corporativa o se piense que son lo mismo, pero en realidad existen diferencias entre ambas y es muy importante tenerlas claras. La imagen, a diferencia de la identidad, no se puede captar a través de los sentidos, es más bien un factor emocional.
      .col-lg-4.col-10.pe-lg-0.ps-lg-0
        img.mm.img-a.img-t.mb-2(src='@/assets/curso/tema1/img10.png' alt="")(data-aos="zoom-in")
      .col-lg-4.col-md-12.col-12.ps-lg-0
        .bg1.p-5
          p.mb-4(data-aos="fade-right") Es la percepción que se tiene de una empresa, producto o servicio y que hace que el mercado desee o no acercarse a esa marca. De la misma forma que una persona es percibida por los demás, las marcas lo son por el mercado y de esto depende el tipo de consumidor para el que sea más atractiva o con el que se identifique más.

    Separador
    #t_1_4.titulo-segundo.mb-5
      h2 1.4 Identidad visual

    .row.justify-content-center.align-items-center(data-aos="zoom-in-left")
      .col-md-12.col-12.col-lg-12
        .bloque-texto-a.color-acento-contenido.prim.p-4.p-md-5.mb-5 
          .row.m-0.align-items-center.justify-content-between
            .col-lg-4.mb-4.mb-lg-0
              img.img-a.img-t(src='@/assets/curso/tema1/img11.svg', alt='')(data-aos="zoom-in")
            .col-lg-8
              .bloque-texto-a__texto.p-4
                p.mb-0 La identidad visual tiene estrecha relación con la imagen y la identidad corporativa, al ser un elemento muy importante para las Mipymes en la actualidad; debido a que permite que las acciones que la empresa realice en cuanto a comunicación en los diferentes medios, conserven la estética y garantice que la imagen y la identidad de la marca no se afecten o se malinterpreten.
    
    .titulo-tercer-nivel.mb-5(data-aos="fade-right")
            img.titulo-tercer-nivel__icon(src='@/assets/curso/bg/1.svg')
            h3.titulo-tercer-nivel__text.mb-0.px-0.py-2  Elementos de la identidad visual
    
    p.mb-4(data-aos="fade-right") Es necesario que se tengan en cuenta los siguientes elementos de la identidad visual, con el propósito de hacer un manejo adecuado de la comunicación:
    
    .row.justify-content-center.align-items-center.mb-0
      .col-lg-4
        figure(data-aos="zoom-in")
          img.img-a.img-t(src="@/assets/curso/tema1/img12.svg", alt="alt").img400.m-auto
      .col-lg-8
        p 
        SlyderF.custom.mb-5(columnas="col-lg-6 col-xl-6 col-md-6")
          .tarjeta.tarjeta--slyder.bg2.p-4.shadow
            .row.justify-content-center.mb-3
              .col-6
                img.img-a.img-t(src="@/assets/curso/tema1/img13.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
            .row.justify-content-center.mb-3
              .col-10.mb-4
                .bg3.p-1
                  p.text-center.text-white.mb-0 Diseño del logo
              p.mb-0.text-center Medidas, escalas, variaciones.
          .tarjeta.tarjeta--slyder.bg2.p-4
            .row.justify-content-center.mb-3
              .col-6
                img.img-a.img-t(src="@/assets/curso/tema1/img14.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
            .row.justify-content-center.mb-3
              .col-10.mb-4
                .bg3.p-1
                  p.text-center.text-white.mb-0 Colores corporativos
              p.mb-0.text-center Paletas, significados, psicología.
          .tarjeta.tarjeta--slyder.bg2.p-4
            .row.justify-content-center.mb-3
              .col-6
                img.img-a.img-t(src="@/assets/curso/tema1/img15.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
            .row.justify-content-center.mb-3
              .col-10.mb-4
                .bg3.p-1
                  p.text-center.text-white.mb-0 Tipografías
              p.mb-0.text-center Fuentes y familias utilizadas en el logo y en todos los elementos de comunicación de la empresa.
          .tarjeta.tarjeta--slyder.bg2.p-4
            .row.justify-content-center.mb-3
              .col-6
                img.img-a.img-t(src="@/assets/curso/tema1/img16.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
            .row.justify-content-center.mb-3
              .col-10.mb-4
                .bg3.p-1
                  p.text-center.text-white.mb-0 Aplicación del logo
              p.mb-0.text-center Uso de la marca en elementos de la empresa; promocionales, papelería comercial, uniformes e identificación de personal, identificación y decorado de la empresa, tanto en medios físicos como online.
          .tarjeta.tarjeta--slyder.bg2.p-4
            .row.justify-content-center.mb-3
              .col-6
                img.img-a.img-t(src="@/assets/curso/tema1/img17.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
            .row.justify-content-center.mb-3
              .col-10.mb-4
                .bg3.p-1
                  p.text-center.text-white.mb-0 Marca dinámica
              p.mb-0.text-center Uso del logo y sus componentes en medios audiovisuales.        


    Separador
    #t_1_5.titulo-segundo.mb-5
      h2 1.5 Construcción de la identidad corporativa      

    p.mb-4(data-aos="fade-right") Construir la identidad corporativa de una empresa, es un proceso que implica el desarrollo de un exhaustivo análisis de diferentes variables y factores, es importante tener en cuenta que con este elemento se va a mostrar la empresa, el producto o servicio ante el mercado y todos los actores que en él intervienen; de ahí la importancia de realizar este proceso con disciplina y sin olvidar ningún detalle, identificando los siguientes elementos:

    .row.justify-content-center.align-items-center.mb-5
      .col-lg-6
        LineaTiempoD.color-acento-botones
          p(numero="1" titulo="Brief") Como ya es costumbre, para el desarrollo de estrategias de comunicación y mercadeo de una empresa, siempre el punto de partida es el brief y en la identidad corporativa no es la excepción, siendo un elemento vital de la comunicación de la compañía. Algunos modelos del brief incluyen elementos de la planeación estratégica de la empresa; sin embargo, es importante tenerlos en cuenta y hacerles un análisis detallado: misión, visión, políticas de la empresa, filosofía y valores. Estos son factores que pueden hacer presencia en el diseño de marca y en el modelo comunicacional que se defina para la empresa, producto o servicio.
          p(numero="2" titulo="Propuesta de valor") Es uno de los elementos de comunicación más relevantes para la compañía. Se enfoca en el beneficio que el producto, servicio o empresa otorga al consumidor, convirtiéndose en la razón por la cual es adquirido.
          p(numero="3" titulo="Análisis del consumidor") Es importante que la marca represente claramente al consumidor; no basta con la segmentación, es muy importante conocer aspectos psicográficos del #[em target].
          p(numero="4" titulo="Personalidad de marca") Este punto puede definir aspectos muy importantes de la marca y de su identidad. Es vital que el empresario entienda que la marca no le pertenece, ya que es de los consumidores y es para ellos que debe diseñarse; los colores, los gráficos, los símbolos y el estilo de comunicación depende de la personalidad de la marca.
          .row(numero="5" titulo="Formato")
            .col-lg-12 
              p.mb-4 Definición del formato gráfico que se adoptará, de acuerdo con la necesidad y estilo que se le va a dar a la identidad:
              .row.justify-content-center.align-items-center
                .col-lg-6.col-md-6.col-12.mb-3
                  .bg4.p-2
                    img.img-a.img-t.mb-4.my-2(src="@/assets/curso/tema1/img19.svg", alt="alt")(data-aos="zoom-in")
                    h3.mb-4.text-center Logotipo
                    p.mb-3.text-center Logos creados exclusivamente con tipografía.
                .col-lg-6.col-md-6.col-12.mb-3
                  .bg4.p-2
                    img.img-a.img-t.mb-4.mt-4.my-2(src="@/assets/curso/tema1/img20.svg", alt="alt")(data-aos="zoom-in")
                    h3.mb-4.text-center Isotipo
                    p.mb-4.text-center El símbolo o ícono que representa la marca.
          
          .row.justify-content(numero="6" titulo="Naming")
            .col-lg-12 
              p.mb-4 Es el proceso de creación del nombre para un producto, un servicio o una empresa. El nombre o la nominación de una compañía se puede dividir en dos:
              img.img-a.img-t.mb-3.left(src="@/assets/curso/tema1/img21.svg", alt="alt")(data-aos="zoom-in")
            h4.mb-3 Identificación 
            p.mb-4 En sentido estricto; es decir, el proceso por el cual la institución va asumiendo una serie de atributos que definen qué y cómo es.
            .row
              .col-lg-12
                img.img-a.img-t.mb-3.left(src="@/assets/curso/tema1/img22.svg", alt="alt")(data-aos="zoom-in")
              h4.mb-3 Denominación 
              p.mb-4 Es decir, la codificación de la identidad anterior, mediante su asociación con unos nombres que permitan decir quién es esa institución.
              p.mb-4 Estos nombres pueden producirse mediante diversos mecanismos lingüísticos.
      .col-8.col-lg-6.col-md-10
        figure
          img(src="@/assets/curso/tema1/img18.svg", alt="alt")(data-aos="zoom-in")

    .row.align-items-center.justify-content-center.mb-4
      .col-lg-12.col-md-12.col-12
        .row.justify-content-start
          .col-lg-12
            .d-flex.align-items-center
              img.w-card-icon(src="@/assets/curso/tema1/img23.svg")(data-aos="zoom-in")
              h3.bg13.py-2.w-card-text Desarrollo del nombre de marca (naming)

    p.mb-4(data-aos="fade-right") El desarrollo del nombre de marca, conocido como naming, implica un proceso creativo y estratégico para crear un nombre distintivo y memorable que refleje la identidad y los valores de la empresa. Este proceso considera aspectos lingüísticos, culturales y de mercado, asegurando que el nombre sea fácil de pronunciar, recordar y que no tenga connotaciones negativas en ningún idioma o región relevante. Un buen nombre de marca debe ser único, evocativo y alineado con la misión y visión de la empresa, facilitando su posicionamiento y reconocimiento en el mercado.

    .cont_5_1.mb-5
      .row.justify-content-center
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crrd_hover_txt
            .crrd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img24.png' alt="")
            .crrd_hover_txt--body.colt
              h5.mb-3.text-center.text-white Nombre para la empresa
              p.mt-4.text-white.mb-0.text-center En caso de que el proyecto implique, además de la creatividad gráfica, la propuesta de opciones de posibles nombres para una empresa, organización o marca, el diseñador o estudio de diseño deberán llevar a cabo una investigación acerca de lo que se requiere comunicar.
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crrd_hover_txt
            .crrd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img25.png' alt="")
            .crrd_hover_txt--body.colt
              h5.mb-3.text-center.text-white Filtraje de nombre
              p.mt-4.text-white.mb-0.text-center Seguidamente, se desarrollan técnicas creativas con las cuales se generan varias opciones de nombre y de la totalidad de conceptos generados a raíz de palabras conocidas, así como términos nuevos; el trabajo debe contemplar un filtraje de las soluciones de nombre que mejor satisfagan los requerimientos de la marca. 
        .col-lg-4.mb-4.mb-lg-0.col-md-6(data-aos="zoom-in")
          .crrd_hover_txt
            .crrd_hover_txt--img
              figure
                img(src='@/assets/curso/tema1/img26.png' alt="")
            .crrd_hover_txt--body.colt
              h5.mb-3.text-center.text-white Selección de nombre
              p.mt-4.text-white.mb-0.text-center De allí, se le presenta al cliente una lista entre diez y veinte opciones, para que seleccione los cinco que considera óptimos y se sometan posteriormente al trámite de registro de nombre como marca o nombre comercial.
    
    p.mb-4(data-aos="fade-right") El nombre de marca debe responder a las siguientes características:

    .row.justify-content-center.align-items-center.mb-5
      .col-lg-12
        LineaTiempoD.color-acento-botones
          .row.justify-content-center.align-items-center.p-3(numero="1" titulo="Corto")
            .col-lg-3
              img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img28.svg", alt="alt")(data-aos="zoom-in")
            .col-lg-9
              p.mb-4 Un nombre largo o con demasiadas palabras tiende a tener menor poder de recordación, mientras que uno corto y sencillo queda con mayor facilidad en la memoria del mercado.
          .row.justify-content-center.align-items-center.p-3(numero="2" titulo="Fácil de pronunciar")
            .col-lg-3
              img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img29.svg", alt="alt")(data-aos="zoom-in")
            .col-lg-9
              p.mb-4 Las palabras enredadas, en idiomas distintos a los dominados por el mercado o con combinaciones de letras que dificultan la pronunciación pueden hacer que la marca pierda reconocimiento o se genere una barrera para el proceso de compra. Tal es el caso del champú de marca registrada H&S, cuyo nombre original es Head & Shoulders, por lo que, a pesar de su calidad y efectividad para controlar la caspa, tenía un nivel muy bajo en ventas en Colombia, razón que obligó a la empresa a generar un nuevo nombre: H&S, más sencillo de pronunciar y de recordar.
          .row.justify-content-center.align-items-center.p-3(numero="3" titulo="Sonoro")
            .col-lg-3
              img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img30.svg", alt="alt")(data-aos="zoom-in")
            .col-lg-9
              p.mb-4 Las palabras en general son muy sonoras y armoniosas cuando son pronunciadas, las marcas deben tener estas mismas características; en el idioma español hay combinaciones de letras que le restan sonoridad a las palabras o se escuchan extraño; por ejemplo: &#60;inmaterial&#62;, debido a que la combinación de las letras &#60;n&#62; y &#60;m&#62; hacen que la sonoridad cambie y se sienta extraña. Lo ideal es utilizar nombres compuestos cortos que comiencen por la misma letra, como se puede percibir con la marca registrada Coca Cola; esto genera ritmo y armonía.
          .row.justify-content-center.align-items-center.p-3(numero="4" titulo="Relación con el beneficio")
            .col-lg-3
              img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img31.svg", alt="alt")(data-aos="zoom-in")
            .col-lg-9
              p.mb-4 Lo ideal es que el nombre de la marca relacione de alguna forma la propuesta de valor del producto o servicio.
          .row.justify-content-center.align-items-center.p-3(numero="5" titulo="No usar siglas")
            .col-lg-3
              img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img32.svg", alt="alt")(data-aos="zoom-in")
            .col-lg-9
              p.mb-4 Si bien hay algunas marcas que son construidas con iniciales, estas son más complicadas de recordar y generan menos empatía con el mercado objetivo.
          .row.justify-content-center.align-items-center.p-3(numero="6" titulo="Registrable")
            .col-lg-3
              img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img27.svg", alt="alt")(data-aos="zoom-in")
            .col-lg-9
              p.mb-4(data-aos="fade-right") Es importante que el nombre de la marca pueda ser objeto de registro; es decir, que ninguna otra empresa en el país pueda hacer uso de él para un producto de la misma categoría. Una primera verificación se puede realizar a través de la herramienta Google Adwords, donde verifica si el nombre de marca tiene altos niveles de búsqueda y si hay otros similares con respecto al posicionamiento.
      
    .titulo-segundos.mb-5
      h2 Tipos de nombres
    
    .row.justify-content-center.align-items-center(data-aos="zoom-in-left")
      .col-md-12.col-12.col-lg-12
        .bloque-texto-a.color-acento-contenido.prim.p-4.p-md-5.mb-5 
          .row.m-0.align-items-center.justify-content-between
            .col-lg-4.mb-4.mb-lg-0
              img.img-a.img-t(src='@/assets/curso/tema1/img33.svg', alt='')(data-aos="zoom-in")
            .col-lg-8
              .bloque-texto-a__texto.p-5
                p.mb-0 Existen varios tipos de nombres que se pueden crear, de acuerdo con el tipo de empresa, el mercado objetivo y las necesidades de comunicación de la marca:
    
    p.mb-4 El nombre de marca debe responder a las siguientes características:

    
    TabsA.color-acento-botones.mb-5
      .tarjeta.color-acento-botones.p-4(titulo="Simbólicos")
        h4 Simbólicos
        .row.justify-content-start.align-items-center
          .col-lg-6.col-md-6.col-12
            p.mb-4(data-aos="fade-right") Imagen, figura o símbolo con que se representa un concepto moral o intelectual, a través de la analogía. Un ejemplo de ello, son las siguientes marcas registradas:
            img.img-a.img-t.left.mb-4(src='@/assets/curso/tema1/img34.svg', alt='')(data-aos="zoom-in")
          .col-lg-6.col-md-6.col-12
            ol.lista-ol--cuadro.lista-ol--separador
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 1
                | Visa
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 2
                | Camel
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 3
                | Pelikan
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 4
                | Omega
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 5
                | Nestlé
      .tarjeta.color-acento-botones.p-4(titulo="Descriptivos")
        h4 Descriptivos
        .row.justify-content-start.align-items-center
          .col-lg-6.col-md-6.col-12
            p.mb-4(data-aos="fade-right") Explicar, definir o representar con detalle las cualidades, características o circunstancias de algo o de alguien. Se pueden tomar como ejemplo las marcas registradas que se indican a continuación:
            img.img-a.img-t.left.mb-4(src='@/assets/curso/tema1/img35.svg', alt='')(data-aos="zoom-in")
          .col-lg-6.col-md-6.col-12
            ol.lista-ol--cuadro.lista-ol--separador
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 1
                | Mundial Assistance
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 2
                | Banco Interamericano de Desarrollo
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 3
                | Caja de Pensiones
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 4
                | Barco del Sabor
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 5
                | Museo Español de Arte Contemporáneo
      .tarjeta.color-acento-botones.p-4(titulo="Patronímicos")
        h4 Patronímicos
        .row.justify-content-start.align-items-center
          .col-lg-6.col-md-6.col-12
            p.mb-4 En las culturas griega y romana, los nombres que derivan del nombre del padre o de otro antepasado, servían para señalar la afiliación a una determinada familia. Este tipo de nombres funcionaba esencialmente como una marca registrada del linaje familiar, Por ejemplo, estas marcas registradas:
            img.img-a.img-t.left.mb-4(src='@/assets/curso/tema1/img36.svg', alt='')(data-aos="zoom-in")
          .col-lg-6.col-md-6.col-12
            ol.lista-ol--cuadro.lista-ol--separador
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 1
                | Lacoste
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 2
                | Rockefeller Foundation
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 3
                | Johnson & Johnson
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 4
                | Mercedes Benz
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 5
                | Banco Herrero
      .tarjeta.color-acento-botones.p-4(titulo="Toponímicos")
        h4 Toponímicos
        .row.justify-content-start.align-items-center
          .col-lg-6.col-md-6.col-12
            p.mb-4(data-aos="fade-right") Origen y significación de los nombres propios de lugar. Lo anterior, se refleja en las siguientes marcas registradas:
            img.img-a.img-t.left.mb-4(src='@/assets/curso/tema1/img37.svg', alt='')(data-aos="zoom-in")
          .col-lg-6.col-md-6.col-12
            ol.lista-ol--cuadro.lista-ol--separador
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 1
                | Banco de Bogotá
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 2
                | Banco Santander
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 3
                | Europalia
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 4
                | Principado de Asturias
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 5
                | Aerolíneas Argentinas
      .tarjeta.color-acento-botones.p-4(titulo="Contracciones")
        h4 Contracciones
        .row.justify-content-start.align-items-center
          .col-lg-6.col-md-6.col-12
            p.mb-4(data-aos="fade-right") Reducción de dos palabras contiguas al fusionarse las respectivas vocales finales e iniciales en una sola palabra. Así como se puede observar en estas marcas registradas:
            img.img-a.img-t.left.mb-4(src='@/assets/curso/tema1/img38.svg', alt='')(data-aos="zoom-in")
          .col-lg-6.col-md-6.col-12
            ol.lista-ol--cuadro.lista-ol--separador
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 1
                | Postobón
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 2
                | Benelux
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 3
                | IBM
              li 
                .lista-ol--cuadro__vineta.v--green
                  span 4
                | Bancolombia
    
    .tarjeta--container.row.mb-5
      .col-md.tarjeta.color-primario.pri8.p-5
        .row.justify-content.mb-3
          p.mb-4.my-5(data-aos="fade-right") Para el diseño de un ícono abstracto, se pueden seguir las siguientes características, teniendo en cuenta que un símbolo circular puede tener varios significados desde el punto de vista óptico y conceptual.
      .col-md.tarjeta.color-primario.pri9.p-5
        .row.justify-content.mb-3
          p.mb-4.my-5.text-white(data-aos="fade-right") Una personalidad de marca óptima no tiene que ser necesariamente una que le guste al consumidor (aunque ello es útil), sino que a veces es más importante que el consumidor la respete o confíe en ella. (Llopis, 20515, pág. 40)
    
    .row.align-items-center.justify-content-center.mb-4
      .col-lg-12.col-md-12.col-12
        .row.justify-content-start
          .col-lg-12
            .d-flex.align-items-center
              img.w-card-icon(src="@/assets/curso/tema1/img39.svg")(data-aos="zoom-in")
              h3.bg13.py-2.w-card-text Características de un ícono abstracto:
    
    SlyderF.custom.mb-3(columnas="col-lg-4 col-xl-4 col-md-6")
      .tarjeta.tarjeta--slyder.bg2.p-4
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/1.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Simboliza simplicidad, estabilidad y confiabilidad, ideal para marcas que buscan mensajes claros y directos.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/2.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Representa contraste, enfoque y dinamismo, útil para destacar características únicas o innovación.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/3.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Los occidentales acostumbran a imaginar el movimiento de izquierda a derecha, como ocurre con la caligrafía de esta región. Si se une la flecha al círculo, se producirá inmediatamente la sensación de movimiento. Este símbolo representa movimiento y proyección.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/4.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Eliminando la flecha y trasladando el círculo blanco a arriba y a la izquierda, se transforma en una esfera que rueda velozmente. El mensaje que transmite es de movimiento y velocidad.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/5.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Al desplazar el círculo blanco a la derecha, el efecto visual cambia, ahora transmite estatismo, pues en esta posición el círculo blanco da la impresión de haber llegado a un punto del que difícilmente puede ascender. Este símbolo representa pesadez.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/6.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center El cuadrado en su forma básica da la sensación de firmeza, debido a su apoyo amplio sobre la base; da la impresión de encierro, rigidez y poca flexibilidad.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/7.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Desplazando el cuadrado de forma que se apoye sobre un solo vértice, cambia la percepción; en esta posición da la sensación de inestabilidad, lo que transmite incertidumbre.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/8.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Inclinado a la derecha connota la subida de una pendiente con dificultad y con un gran peso de por medio.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/9.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Inclinado hacia la izquierda, se percibe como un objeto que cae deliberadamente, representando desorden e imprecisión.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/7.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center El triángulo es una figura con un alto contenido místico; en su forma básica, un triángulo equilátero representa estabilidad y proyección divina y crecimiento exponencial.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/8.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Esta forma indica proyección, ascenso y estabilidad.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/9.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Esta forma indica retroceso. No es muy recomendable para culturas occidentales.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/10.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Desplazando el cuadrado de forma que se apoye sobre un solo vértice, cambia la percepción; en esta posición da la sensación de inestabilidad, lo que transmite incertidumbre.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/11.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Inclinado a la derecha connota la subida de una pendiente con dificultad y con un gran peso de por medio.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/12.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Inclinado hacia la izquierda, se percibe como un objeto que cae deliberadamente, representando desorden e imprecisión.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/13.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Esta forma connota caída rápida y de por sí, la punta es amenazante y agresiva.
      .tarjeta.tarjeta--slyder.bg2.p-4.shadow
        .row.justify-content-center.mb-3
          .col-6
            img.img-a.img-t.mb-4(src="@/assets/curso/tema1/14.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
          p.mb-0.text-center Un vértice de un triángulo que toca un círculo se interpreta como un elemento que al tocar a otro lo llena de energía.
    
    figcaption.mb-5 Fuente de imágenes: SENA (2020)
    
    p.mb-4(data-aos="fade-right") El nombre de marca  debe responder  a las siguientes características.
    
    .row.justify-content-center.align-items-center.mb-5
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-4(src="@/assets/curso/tema1/img40.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4.mt-4
          p.mb-0.text-center Símbolo circular
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-4(src="@/assets/curso/tema1/img41.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4.mt-4
          p.mb-0.text-center Símbolo cuadrado
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-5(src="@/assets/curso/tema1/img42.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4.mt-4
          p.mb-0.text-center Símbolo triangular
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-2(src="@/assets/curso/tema1/img43.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4
          p.mb-0.text-center Símbolo variado

    .titulo-segundos.mb-5
      h2 Creación de personajes

    p.mb-4(data-aos="fade-right") Algunas marcas debido al mercado objetivo, al estilo de la comunicación o al tipo de producto, implementan un personaje como elemento diferenciador de su marca; este es el caso de productos dirigidos a niños, alimentos, comidas rápidas y en otras épocas, muy común en servicios de banca y seguros.
    
    .row.justify-content-evenly.mb-5
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-4(src="@/assets/curso/tema1/img44.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4.mt-4
          p.mb-0.text-center Tigre Toño. Zucaritas de Kellogg’s
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-3(src="@/assets/curso/tema1/img45.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4.mt-3
          p.mb-0.text-center Llantas Michelin
      .col-lg-3.col-md-6.col-12.mb-3
        img.img-a.img-t.mb-0.my-1(src="@/assets/curso/tema1/img46.svg", alt="alt").img100.m-auto(data-aos="zoom-in")
        .bg5.p-4.mt-3
          p.mb-0.text-center Pilas Duracell

    .titulo-segundos.mb-5
      h2 Definición de la tipografía

    p.mb-4(data-aos="fade-right") La fuente es un elemento de suma importancia en el desarrollo de una marca; ya se vio que hay algunas cuya estructura se basa exclusivamente en este elemento (logotipos). Ahora, es momento de conocer algunas características de las tipografías que son vitales para el desarrollo de la identidad corporativa de una empresa:
    
    .row.justify-content-center.mb-5
      .col-lg-8.col-md-12.col-12.mb-3
        img.img-a.img-t(src="@/assets/curso/tema1/img47.svg", alt="alt")(data-aos="zoom-in")

    .row.justify-content-center.mb-4
      .col-lg-10.col-md-12.col-12

        .row.justify-content-center.mb-3
          .col-lg-2.col-md-2.col-2
            img.img-a.img-t(src='@/assets/curso/tema1/img48.svg' alt='AvatarTop')(data-aos="zoom-in")
          .col-lg-1.col-md-1.col-1
            .br-cus.mb-3
          .col-lg-9.col-md-9.col-9
            h4.mb-4 Fuente tipográfica
            p.mb-4 Es la que se define como estilo o apariencia de un grupo completo de caracteres, números y signos, regidos por unas características comunes.
    
        .row.justify-content-center.mb-3
          .col-lg-2.col-md-2.col-2
            img.img-a.img-t(src='@/assets/curso/tema1/img49.svg' alt='AvatarTop')(data-aos="zoom-in")
          .col-lg-1.col-md-1.col-1
            .br-cus.mb-3
          .col-lg-9.col-md-9.col-9
            h4.mb-4 Familias tipográficas
            p.mb-4 Conjunto de tipos basados en una misma fuente, con algunas variaciones; tales como, el grosor, la anchura y la inclinación, pero manteniendo características comunes.

        .row.justify-content-center.mb-3
          .col-lg-2.col-md-2.col-2
            img.img-a.img-t(src='@/assets/curso/tema1/img50.svg' alt='AvatarTop')(data-aos="zoom-in")
          .col-lg-1.col-md-1.col-1
            .br-cus.mb-3
          .col-lg-9.col-md-9.col-9
            h4.mb-4 Grupos de familias tipográficas
            p.mb-4 En el transcurso de la historia y debido a tendencias, estilos y el afán de diferenciarse, los clanes se crearon varios grupos de familias tipográficos. Por ello, es importante conocer los más utilizados en la actualidad:


    TabsA.color-acento-botones.mb-5
      .tarjeta.color-acento-botones.p-4(titulo="SERIF")
        h4 Serif
        .row.justify-content-evenly.align-items-center
          .col-lg-12.col-md-12.col-12
            p.mb-4 Son tipografías que presentan terminales en sus puntas con trazos o curvas terminales. Las serifas se crearon para que las letras tuviesen una separación entre sí y facilitaran la lectura. Actualmente, son pocas la marcas que llevan este tipo de letras. Algunas fuentes conocidas con serifa son: Times, Bodoni o Garamond.
            .row.justify-content-evenly.align-items-center
              .col-lg-4.col-md-4.col-12.mb-3
                img.img-a.img-t(src='@/assets/curso/tema1/img54.svg' alt='AvatarTop')(data-aos="zoom-in")
              .col-lg-4.col-md-4.col-12.mb-3
                img.img-a.img-t(src='@/assets/curso/tema1/img55.svg' alt='AvatarTop')(data-aos="zoom-in")
              .col-lg-4.col-md-4.col-12.mb-3
                img.img-a.img-t(src='@/assets/curso/tema1/img57.svg' alt='AvatarTop')(data-aos="zoom-in")
      .tarjeta.color-acento-botones.p-4(titulo="SAN SERIF")
        h4 San Serif
        .row.justify-content-evenly.align-items-center
          .col-lg-12.col-md-12.col-12
            p.mb-4 Término usado para describir las letras que no tienen pequeños rasgos terminales. También llamados caracteres grotescos, sin remate o de palo seco. En la actualidad, son los tipos de fuentes más utilizados en el desarrollo de marcas por su estética y sencillez. Las fuentes san-serif más reconocidas son: Helvética, Futura o Gill Sans.
            .row.justify-content-evenly.align-items-center
              .col-lg-4.col-md-4.col-12.mb-3
                img.img-a.img-t(src='@/assets/curso/tema1/img51.svg' alt='AvatarTop')(data-aos="zoom-in")
              .col-lg-4.col-md-4.col-12.mb-3
                img.img-a.img-t(src='@/assets/curso/tema1/img52.svg' alt='AvatarTop')(data-aos="zoom-in")
              .col-lg-4.col-md-4.col-12.mb-3
                img.img-a.img-t(src='@/assets/curso/tema1/img53.svg' alt='AvatarTop')(data-aos="zoom-in")
      .tarjeta.color-acento-botones.p-4(titulo="GÓTICA")
        h4 Gótica
        .row.justify-content
          .col-lg-8.col-md-8.col-12
            p.mb-5 De acuerdo con las definiciones del Glosario Gráfico #[em web] de Sánchez (2020):
            p.mb-4 En tipografía, cualquier fuente de imprenta con apariencia similar a las usadas en la Baja Edad Media (la época del Gótico, de ahí su nombre). Los caracteres góticos son de difícil legibilidad. Ese tipo de fuentes fueron las primeras usadas en la imprenta, ya en pleno Renacimiento.
          .col-lg-4.col-md-4.col-12
            img.img-a.img-t(src='@/assets/curso/tema1/img58.svg' alt='AvatarTop')(data-aos="zoom-in")
      .tarjeta.color-acento-botones.p-4(titulo="MANUSCRITA")
        h4 Manuscrita
        .row.justify-content
          .col-lg-4.col-md-12.col-12
            p.mb-4 Son tipografías realizadas a partir de caligrafía, tiene trazos y formas más sencillas, algunas con formas redondas.
          .col-lg-4.col-md-6.col-12.mb-3
            img.img-a.img-t(src='@/assets/curso/tema1/img59.svg' alt='AvatarTop')(data-aos="zoom-in")
          .col-lg-4.col-md-6.col-12.mb-3
            img.img-a.img-t(src='@/assets/curso/tema1/img60.svg' alt='AvatarTop')(data-aos="zoom-in")

    p.mb-4(data-aos="fade-right") En el desarrollo de una marca, la tipografía debe seleccionarse con base en las características del mercado y del producto, teniendo en cuenta que los represente adecuadamente. Adicional, la tipografía debe ser legible y verse de forma estética y armoniosa en todos los medios donde se utilice.

    .titulo-segundos.mb-5
      h2 Selección de paleta de colores
    
    p.mb-4(data-aos="fade-right") Para la selección de la paleta de colores, es necesario seguir las siguientes recomendaciones:

    .row.justify-content-center.align-items-center.mb-5
      .col-10.col-lg-4.col-md-9.mb-3
        figure
          img.img-a.img-t(src="@/assets/curso/tema1/img61.svg", alt="alt")(data-aos="zoom-in")
      .col-lg-8
        LineaTiempoD.color-acento-botones
          p(numero="1" titulo="Seleccionar una paleta pequeña") Si bien hay marcas en las que implica tener una paleta amplia de colores, como por ejemplo en productos para niños, lo ideal es que un producto o servicio esté representado por una paleta de máximo tres colores, esto no quiere decir que la marca se debe limitar a esta para el desarrollo de la comunicación.
          p(numero="2" titulo="Tener en cuenta la categoría") Todos los productos pertenecen a una categoría y a una industria en particular y en cada una de ellas hay colores que por sus características son más adecuados y representativos, sin llegar a parecerse mucho a la competencia.
          p(numero="3" titulo="La personalidad de marca") Ya se ha mencionado que la marca tiene personalidad y que mejor que los colores y su expresividad para hacerla evidente. Por este motivo, en este material veremos que los colores responden a rasgos psicológicos que pueden generar empatía con el mercado.
          
    p.mb-4(data-aos="fade-left") La paleta de colores para el diseño de la identidad corporativa de un producto, servicio o empresa representa una decisión que está ligada a las características del mercado y del producto, ya que cada uno tiene afinidad por ciertos colores y estos a su vez, generan una reacción en el consumidor que se expresa a través de actitudes presentes en el inconsciente.
    p.mb-4(data-aos="fade-right") Ya en este punto, es necesario conocer un poco de la teoría del color:

    .row
      figure.mb-5
        .video
          iframe(width="560" height="315" src="https://www.youtube.com/embed/fuZtQG1iOtg?si=vl56bRoxbVN5E-mr" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen)
        figcaption Video. Bases de la teoría del color
  
    .titulo-segundos.mb-5
      h2 Sistemas de colores primarios

    .row.justify-content-center.align-items-center(data-aos="zoom-in-left")
      .col-md-12.col-12.col-lg-12
        .bloque-texto-a.color-acento-contenido.prim.p-4.p-md-5.mb-5 
          .row.m-0.align-items-center.justify-content-between
            .col-lg-4.mb-4.mb-lg-0
              img.img-a.img-t(src='@/assets/curso/tema1/img62.svg', alt='')(data-aos="zoom-in")
            .col-lg-8
              .bloque-texto-a__texto.p-4
                p.mb-0(data-aos="fade-right") Los colores se producen por la reflexión y absorción de la luz y su longitud de onda, y su combinación produce otros colores. El ojo humano percibe los colores primarios de manera pasiva, mientras que los demás colores los hace gracias a la estimulación que ejercen las texturas y composiciones químicas de los elementos sobre la luz. En el mundo de los colores existen dos sistemas básicos, estos se implementan de acuerdo con el medio que se vaya a utilizar, los impresos utilizan el CMYK y los digitales el RGB.
    
    .row.justify-content-center.align-items-center.mb-5
      .col-lg-12
        LineaTiempoD.color-acento-botones
          .row.justify-content-center.align-items-center(numero="1" titulo="Sistema CMYK")
            .col-lg-8
              p.mb-4(data-aos="fade-right") Son las siglas en inglés de los colores cian, magenta, amarillo y negro, que son las cuatro tintas utilizadas en el proceso de impresión por cuatricromía. La combinación de estos colores en diferentes proporciones da como resultado todos los colores y matices. El sistema CMYK es sustractivo, puesto que los colores secundarios y terciarios se sustraen de la combinación de los primarios entre sí o de estos con los secundarios.
            .col-lg-4
              img.img-a.img-t.mb-4(src="@/assets/curso/tema1/img63.svg", alt="alt")(data-aos="zoom-in")
            .row.justify-content-center.align-items-center(data-aos="zoom-in-left")
              .col-lg-12
                .caja1.p-4.mb-5
                  .row.justify-content-around.align-items-center
                    .col-3.col-sm-2.col-lg-2.d-none.d-lg-block
                      img.img-a.img-t(src="@/assets/curso/tema1/img64.svg")
                    .col
                      .row.justify-content-between.align-items-center
                        .col.mb-3.mb-sm-0
                          h4.mb-3.text-white.my-3 #[b Colores secundarios y terciarios CMYK en el círculo cromático.]
                        .col-sm-auto
                          a.boton.color-acento-botones(href="https://paletton.com/#uid=1000u0kllllaFw0g0qFqFg0w0aF" target="_blank")
                            span Enlace #[em web]
                            i.fas.fa-file-download
                                
          .row.justify-content-center.align-items-center(numero="2" titulo="Sistema RGB")
            .col-lg-8
              p.mb-4 #[em Red, Green, Blue] / Rojo, Verde, Azul. Modelo de color usado por los monitores y TV, basado en la combinación de luces de esos matices para generar los diferentes colores. Es el modelo usado por casi todos los mapas de bits para definir los que se van a utilizar. El RGB es aditivo; es decir, los colores se adhieren uno a otro, por lo que se obtienen todos los del espectro luminoso; con la mezcla en cantidades iguales de estos tres, se obtiene el blanco.
              .row.justify-content-center.mb-5
                .col-lg-12
                  .cajon.color-acento-contenido.p-3.mb-4
                    p.mb-0 #[b Para realizar una combinación correcta y armoniosa de los colores y crear una paleta adecuada para una marca, se puede acudir a los siguientes sitios #[em web]:]
                  .row.align-items-center.justify-content-center
                    .col-lg-6.col-md-6.col-12
                      a.anexo.mb-2.mb-lg-0(href="https://color.adobe.com/es/create/color-wheel" target="_blank")
                        .anexo__icono
                          img(src="@/assets/template/icono-link.svg")
                        .anexo__texto
                          p #[b Enlace #[em web].] Adobe Color
                    .col-lg-6.col-md-6.col-12
                      a.anexo.mb-2.mb-lg-0(href="https://paletton.com/#uid=1000u0kllllaFw0g0qFqFg0w0aF" target="_blank")
                        .anexo__icono
                          img(src="@/assets/template/icono-link.svg")
                        .anexo__texto
                          p #[b Enlace #[em web].] Paletón
            .col-lg-4
              img.img-a.img-t.mb-4(src="@/assets/curso/tema1/img65.svg", alt="alt")(data-aos="zoom-in")
            
    .titulo-segundos.mb-5
      h2 Psicología del color

    p.mb-4(data-aos="fade-right") La psicología del color estudia cómo los diferentes colores afectan las emociones y comportamientos humanos. Los colores pueden evocar respuestas específicas y asociaciones, influyendo en percepciones y decisiones, para ampliar estos datos puede visitar el siguiente enlace donde ampliará esta información:

    .row
      figure.mb-5
        .video
          iframe(width="560" height="315" src="https://www.youtube.com/embed/l67E-_FQT34?si=uW0QH0uZfNeji6el" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen)
        figcaption Video. Psicología Del Color: Significado De Colores En La Publicidad

    .titulo-segundos.mb-5
      h2 Selección de paleta de colores
    p.mb-4(data-aos="fade-left") De igual manera, basado en Garrido (2011. Pág 98-99)
    p.mb-4(data-aos="fade-right") Para la selección de la paleta de colores, es necesario seguir las siguientes recomendaciones:
    
    .row.justify-content-center.mb-5(data-aos="zoom-in")
      .col-lg-12   
        .bloque-texto-g.color-secundario.mi.p-3.p-sm-4.p-md-4
          .bloque-texto-g__img(
            :style="{'background-image': `url(${require('@/assets/curso/tema1/img66.png')})`}"
          )
          .bloque-texto-g__texto.p-4.lo
            .col-sm.mb-5.mb-sm-0
              ul.lista-ul.lista-ul--separador
                li.d-flex
                  .lista-ol--cuadro__vineta.mor
                    span 1
                  p.mb-0 #[b Realismo]<br>Porque ayuda a dar la dimensión y el volumen preciso a los productos.
                li
                li.d-flex
                  .lista-ol--cuadro__vineta.mor
                    span 2
                  p.mb-0 #[b Atención]<br>Mejora el poder de captación óptica, ya que el individuo está acostumbrado a él y reacciona más favorablemente.
                li
                li.d-flex
                  .lista-ol--cuadro__vineta.mor
                    span 3
                  p.mb-0 #[b Psicología]<br>El color expresa disposiciones de ánimo y provoca sinestesias (sentimientos por estímulos), que modifican la actitud y el comportamiento del público objetivo.
                li
                li.d-flex
                  .lista-ol--cuadro__vineta.mor
                    span 4
                  p.mb-0 #[b Estética]<br>El color, en sí mismo, proporciona belleza, y placer.
                li
                li.d-flex
                  .lista-ol--cuadro__vineta.mor
                    span 5
                  p.mb-0 #[b Efectividad]<br>El color adecuado, al mejorar la atención y al actuar sobre la psicología humana, favorece la efectividad del mensaje publicitario.
          

    p.mb-4(data-aos="fade-right") Por lo anterior y basado de igual manera en el autor, la sugerencia con respecto a la utilización de los colores es la siguiente:    
                  
    .row.justify-content-center
      .col-lg-3.col-md-6.mb-3(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img67.png")(data-aos="zoom-in")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq ROJO
            p.mb-3.text-center.peq Productos alimenticios aditivos (salsas, aderezos), restaurante.
      .col-lg-3.col-md-6.mb-3(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img68.png")(data-aos="zoom-in")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq MARRÓN
            p.mb-3.text-center.peq Venta de servicios a clases altas.
      .col-lg-3.col-md-6.mb-3(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img69.png")(data-aos="zoom-in")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq AMARILLO
            p.mb-3.text-center.peq Servicios financieros y de ahorros.
      .col-lg-3.col-md-6.mb-3(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img70.png")(data-aos="zoom-in")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq VERDE
            p.mb-3.text-center.peq Sensaciones de aire, libre - verano.
            
    .row.justify-content-center
      .col-lg-3.col-md-6.mb-4(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img71.png")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq GRIS
            p.mb-3.text-center.peq Alto grado de discriminación, elegante, exclusividad.
      .col-lg-3.col-md-6.mb-4(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img72.png")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq AZUL
            p.mb-3.text-center.peq Promoción hacia hombres.
      .col-lg-3.col-md-6.mb-4(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img73.png")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq ROSA
            p.mb-3.text-center.peq Modas, promociones femeninas, sexo.
      .col-lg-3.col-md-6.mb-4(data-aos="fade-right")
        .borde-22.overflow-hidden.h-100.bg7
          figure
            img.mx-auto(src="@/assets/curso/tema1/img74.png")
          .p-2.align-content-center
            p.fw-bold.text-center.mb-0.peq NEGRO
            p.mb-3.text-center.peq Servicios jurídicos, asesorías.


</template>

<script>
export default {
  name: 'Tema1',
  components: {},
  data: () => ({
    // variables de vue
  }),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
