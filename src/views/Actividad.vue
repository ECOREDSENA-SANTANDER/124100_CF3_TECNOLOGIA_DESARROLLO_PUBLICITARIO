<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de la identidad e imagen corporativa, la construcción de la identidad visual, las herramientas de diseño vectorial y el uso del manual de identidad corporativa.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            '¿Cuál es la principal diferencia entre identidad e imagen corporativa?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'La identidad reúne características propias de la marca y la imagen corresponde a su percepción en el mercado.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'La identidad se limita a la publicidad y la imagen se refiere únicamente al logotipo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Ambas se definen exclusivamente por el nombre comercial.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'La imagen depende solo del formato de los archivos de diseño.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 2,
          texto:
            'Una empresa quiere diferenciarse de sus competidores mediante elementos coherentes con sus valores. ¿Qué debe fortalecer?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Solo la frecuencia de sus anuncios.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'La identidad corporativa.', esCorrecta: true },
            {
              id: 'c',
              texto: 'Únicamente el precio de sus productos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El volumen de publicaciones sin criterios gráficos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 3,
          texto:
            'Un grupo de consumidores considera confiable a una empresa debido a sus experiencias con la marca. ¿Qué concepto se refleja?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El tamaño de la mesa de trabajo.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'El formato del archivo fuente.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'La imagen corporativa.', esCorrecta: true },
            { id: 'd', texto: 'El panel de herramientas.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 4,
          texto: '¿Qué función cumple la identidad visual dentro de una marca?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Sustituir las decisiones de mercadeo.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Establecer únicamente los precios.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Eliminar la necesidad de comunicación.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Representar gráficamente los rasgos que permiten identificarla.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 5,
          texto:
            'Antes de elegir el nombre de una nueva empresa, el equipo reúne y compara varias alternativas. ¿Qué proceso desarrolla?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Propuesta, filtraje y selección del nombre.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Exportación directa del manual final.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Definición exclusiva de formatos impresos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Programación del cronograma de anuncios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 6,
          texto:
            '¿Por qué conviene seleccionar el nombre de marca mediante un proceso de filtraje?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Para asegurar que todas las empresas utilicen nombres semejantes.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Para evaluar opciones acordes con la identidad que se desea construir.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Para reemplazar el estudio del mercado objetivo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Para definir automáticamente el presupuesto publicitario.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 7,
          texto:
            'Una marca utiliza una palabra diseñada con letras características como elemento distintivo. ¿Qué recurso emplea?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Un cronograma.', esCorrecta: false },
            { id: 'b', texto: 'Un mapa de medios.', esCorrecta: false },
            { id: 'c', texto: 'Un logotipo.', esCorrecta: true },
            { id: 'd', texto: 'Un informe de ventas.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 8,
          texto:
            'Una compañía incorpora un personaje para distinguir sus productos y facilitar la conexión con su público. ¿Qué elemento desarrolla?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Un formato contable.', esCorrecta: false },
            { id: 'b', texto: 'Una matriz de proveedores.', esCorrecta: false },
            { id: 'c', texto: 'Una mesa de trabajo.', esCorrecta: false },
            { id: 'd', texto: 'Un personaje de marca.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de la estructura del <i>brief</i> y la segmentación del mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 9,
          texto:
            '¿Qué criterio debe orientar la elección tipográfica de una identidad corporativa?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Que sea legible y represente adecuadamente al producto y su mercado.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Que cambie en cada medio sin ninguna pauta.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Que incluya el mayor número posible de estilos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Que reproduzca siempre la tipografía de la competencia.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 10,
          texto:
            'Una identidad usa fuentes difíciles de leer en formatos digitales e impresos. ¿Qué aspecto conviene corregir?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La distribución de inventarios.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La legibilidad y armonía tipográfica.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'La cobertura comercial de la empresa.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El número de productos del portafolio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 11,
          texto:
            '¿Por qué se analiza la psicología del color al crear una identidad visual?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Porque reemplaza la investigación de consumidores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Porque determina por sí sola las ventas futuras.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Porque los colores influyen en percepciones, emociones y comportamientos.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Porque exige utilizar todos los colores en cada pieza.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 12,
          texto:
            'Una marca selecciona su paleta cromática considerando el producto y el mercado objetivo. ¿Qué principio aplica?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La selección aleatoria de colores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La copia exacta de cualquier marca reconocida.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La exclusión de criterios de comunicación.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'La coherencia del color con las características de la marca.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 13,
          texto:
            '¿Por qué el componente recomienda evitar íconos estándar al crear una marca?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Porque pueden limitar su autenticidad y representatividad.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Porque los archivos vectoriales no permiten formas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Porque todos los diseños deben elaborarse a mano.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Porque impiden incluir tipografía en una identidad.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 14,
          texto:
            'En Illustrator, ¿qué recurso permite crear, seleccionar y manipular objetos gráficos?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'El glosario de términos.', esCorrecta: false },
            { id: 'b', texto: 'El panel de herramientas.', esCorrecta: true },
            {
              id: 'c',
              texto: 'La lista de referencias bibliográficas.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'El cronograma de difusión.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 15,
          texto:
            'Un diseñador necesita crear formas a partir de la unión o intersección de objetos vectoriales. ¿Qué panel utiliza?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'El panel de páginas web.', esCorrecta: false },
            {
              id: 'b',
              texto: 'La herramienta de corrección ortográfica.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Buscatrazos.', esCorrecta: true },
            {
              id: 'd',
              texto: 'El menú de impresión exclusivamente.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 16,
          texto:
            '¿Cuál es una función del espacio de trabajo de Illustrator?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Determinar la personalidad del comprador.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Definir el posicionamiento sin investigación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Sustituir el manual de identidad.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Organizar herramientas, paneles y el área donde se diseña.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 17,
          texto:
            'Durante la elaboración de una identidad, el diseñador conserva un archivo editable y guarda los cambios relevantes. ¿Qué práctica aplica?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Guardar y actualizar el archivo fuente del proyecto.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Exportar solo una imagen sin versión editable.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Eliminar los archivos de las versiones anteriores sin revisión.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cambiar el nombre de marca en cada guardado.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 18,
          texto: '¿Para qué se elabora un manual de identidad corporativa?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Para registrar exclusivamente las ventas mensuales.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Para establecer normas de uso y aplicación de la identidad visual.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Para sustituir el proceso de construcción de la marca.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Para presentar únicamente una campaña temporal.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 19,
          texto:
            'Una empresa observa que cada proveedor utiliza colores y versiones distintas de su marca. ¿Qué documento debe consultar?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La relación de inventarios.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'El historial de facturación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'El manual de identidad corporativa.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'La agenda de reuniones comerciales.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia una adecuada comprensión de los fundamentos de la identidad corporativa y su aplicación.',
          mensaje_incorrecto:
            'Se recomienda revisar los contenidos sobre identidad corporativa, diseño vectorial y manual de identidad.',
        },
        {
          id: 20,
          texto:
            '¿Cómo debe utilizarse el manual de identidad a mediano y largo plazo, según el componente?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Como archivo que se descarta después de la primera campaña.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Como catálogo de precios que cambia cada semana.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Como documento reservado únicamente para diseñar el logotipo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Como guía permanente de comunicación, con actualizaciones sin cambios radicales.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión de la identidad corporativa, el diseño vectorial y el manual de identidad. Continúe aplicando estos conocimientos.',
          mensaje_incorrecto:
            'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos del componente y realice nuevamente el cuestionario.',
        },
      ],
      mensaje_final_aprobado: '¡Excelente! Ha superado la actividad.',
      mensaje_final_reprobado:
        'Le recomendamos volver a revisar el componente formativo e intentar nuevamente la actividad didáctica.',
    },
  }),
}
</script>
