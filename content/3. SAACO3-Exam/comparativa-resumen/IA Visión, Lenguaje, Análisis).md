| Servicio                             | Tipo de IA / Función                                  | Descripción breve                                                                        | Casos de uso principales                             | Modelo Entrenado o Personalizable       | Pago basado en                    |
| ------------------------------------ | ----------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------- | --------------------------------- |
| **Amazon Rekognition**               | Visión por computadora (análisis de imágenes y video) | Detecta objetos, caras, texto, actividades y contenido inapropiado en imágenes y videos. | Control de acceso, análisis de contenido, vigilancia | Preentrenado (con opción Custom Labels) | Por imágenes/video procesados     |
| **Amazon Rekognition Custom Labels** | Visión personalizada                                  | Permite entrenar modelos específicos para detectar objetos o patrones propios.           | Inspección industrial, análisis específico           | Personalizable                          | Por uso del modelo y predicciones |
| **Amazon Textract**                  | Reconocimiento de texto en documentos                 | Extrae texto y datos estructurados de documentos escaneados o imágenes.                  | Automatización de procesos con documentos            | Preentrenado                            | Por página procesada              |
| **Amazon Comprehend**                | Procesamiento de lenguaje natural (NLP)               | Analiza texto para extraer sentimientos, entidades, temas y lenguaje.                    | Análisis de opiniones, clasificación de texto        | Preentrenado                            | Por cantidad de texto analizado   |
| **Amazon Polly**                     | Síntesis de voz                                       | Convierte texto en voz realista con múltiples idiomas y voces.                           | Lectores de texto, asistentes virtuales              | Preentrenado                            | Por caracteres sintetizados       |
| **Amazon Transcribe**                | Reconocimiento automático de voz (ASR)                | Convierte audio en texto transcrito automáticamente.                                     | Subtítulos, análisis de llamadas                     | Preentrenado                            | Por segundos de audio procesado   |
| **Amazon Translate**                 | Traducción automática                                 | Traduce texto entre múltiples idiomas con alta calidad.                                  | Localización, soporte multilingüe                    | Preentrenado                            | Por caracteres traducidos         |
| **Amazon SageMaker**                 | Plataforma de ML completa                             | Permite crear, entrenar y desplegar modelos ML personalizados.                           | Modelos personalizados para cualquier caso de uso    | Totalmente personalizable               | Por instancias y recursos usados  |


| Necesidad                                                  | Servicio recomendado      |
| ---------------------------------------------------------- | ------------------------- |
| Analizar imágenes y videos con IA sin entrenar             | Amazon Rekognition        |
| Detectar objetos personalizados en imágenes                | Rekognition Custom Labels |
| Extraer texto estructurado de documentos                   | Amazon Textract           |
| Análisis de sentimiento y extracción de entidades en texto | Amazon Comprehend         |
| Convertir texto a voz natural                              | Amazon Polly              |
| Transcribir audio a texto                                  | Amazon Transcribe         |
| Traducir texto automáticamente                             | Amazon Translate          |
| Crear modelos ML propios para cualquier problema           | Amazon SageMaker          |