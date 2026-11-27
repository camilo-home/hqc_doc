Estructura sugerida

Te propongo ocho capítulos más anexos. El hilo conductor es que cada decisión de diseño se justifica con la especificación, y cada módulo se valida contra el modelo de referencia y el KAT.

1. Introducción
Contexto y motivación: la amenaza de la computación cuántica a RSA y ECC, y la criptografía poscuántica (PQC).
Por qué HQC: es un KEM basado en códigos, y NIST lo seleccionó en 2025 como algoritmo adicional. Cita la fuente oficial de NIST y la versión de la especificación que usaste (v5.0).
Por qué hardware: latencia, eficiencia y control, frente a las implementaciones en software.
Planteamiento del problema, objetivo general y objetivos específicos. Cada objetivo debe corresponder a un capítulo de resultados.
Alcance y limitaciones desde el inicio: HQC-128, FPGA Cyclone IV, sin contramedidas contra canales laterales. Decirlo aquí evita objeciones del jurado.
Estructura del documento.
2. Marco teórico

Hazlo progresivo, de lo general a lo que necesitas para entender tus módulos.

2.1 Criptografía poscuántica y KEM: definición de KEM (KeyGen, Encaps, Decaps), noción de seguridad IND-CCA2.
2.2 Criptografía basada en códigos: problema de decodificación de síndrome, el anillo F2[x]/(xⁿ−1), peso de Hamming.
2.3 El esquema HQC:
PKE (KeyGen, Encrypt, Decrypt) y la transformada Fujisaki-Okamoto, con el re-cifrado y el rechazo implícito.
El código concatenado Reed-Muller y Reed-Solomon, y su decodificación.
Parámetros HQC-128 (n, w, wr, we, n1, n2) en una tabla.
Tamaños de ek, dk y ct.
2.4 Primitivas simétricas: SHA-3 y SHAKE (FIPS 202), construcción esponja y Keccak, separación de dominio.
2.5 Muestreo: los tres métodos de la especificación (vector uniforme, peso fijo por rechazo, peso fijo por módulo) con su pseudocódigo. Aquí cabe explicar por qué el orden de recorrido importa.
2.6 FPGA y flujo de diseño: arquitectura Cyclone IV (LEs, M9K, multiplicadores), VHDL, Quartus, ModelSim, SignalTap.
2.7 Estado del arte: implementaciones de HQC en hardware y software, y de otros KEM (por ejemplo ML-KEM) para comparar. Busca las referencias tú mismo en las bases de datos. Yo no te inventaría citas.
3. Metodología
Plataforma: DE2-115 con EP4CE115F29C7, y versiones de las herramientas.
Flujo de trabajo: modelo de referencia en Python, diseño en VHDL, simulación por módulo, integración, síntesis y prueba en placa.
Modelo de referencia: cómo verificaste que hqc128.py reproduce el KAT oficial v5.0. Es el punto de partida de toda la validación.
Convenciones de diseño: el protocolo valid/ready, pulsos de un ciclo, ordenamiento de bytes en palabras de 64 bits, formatos de ek, dk y ct, y la regla de nombres de señales. Una tabla de interfaces estándar evita repetir información en cada módulo.
Estrategia de verificación: pruebas por módulo, vectores generados por script, KAT oficial, pruebas negativas con ct corrupto y handshakes aleatorios.
4. Arquitectura general
Diagrama de bloques de todo el sistema y dos o tres diagramas de flujo de datos (keygen, encaps, decaps).
Decisión secuencial frente a paralela: por qué una micro-operación a la vez. Aquí justificas el área frente a la latencia.
Reparto en capas: hqc_encrypt (PKE) frente a la capa KEM (hashes, comparación, rechazo), y qué recursos se reutilizan.
Gestión de memorias dedicadas y rutas de datos.
5. Desarrollo de los módulos

Un apartado por módulo, con la misma plantilla en todos. Esto hace que el capítulo se lea de forma uniforme y que se vean las decisiones.

Plantilla por módulo:

Función y lugar en el algoritmo (referencia a la sección de la especificación).
Algoritmo de referencia (pseudocódigo).
Decisiones de diseño y su justificación.
Arquitectura: diagrama de bloques y diagrama de la FSM.
Interfaz: tabla de puertos y diagrama de tiempos.
Latencia: fórmula en ciclos.
Verificación: qué probaste y con qué vectores.
Problemas encontrados y cómo se resolvieron.

Orden sugerido:

Esponja Keccak y su protocolo de comando.
Muestreadores: sample_vect, rechazo y módulo. Aquí caben las lecciones del algoritmo (duplicados, corrección de Barrett, bitmap, gearbox, alineación del flujo).
poly_mul2 y sparse_xor: multiplicación dispersa por densa, canalizada, plegado en el bit n.
Codificadores y decodificadores RS y RM, con su encadenamiento en decaps.
hqc_keygen.
hqc_encrypt: por qué se creó como PKE independiente.
hqc_encaps.
hqc_decaps: re-cifrado, comparación, rechazo implícito y generación condicional de k_rej.
Integración: el pipeline keygen → encaps → decaps, memorias dk y ct, y el puente JTAG con el cruce de dominios.
6. Verificación y resultados
Verificación funcional: tabla por módulo (vectores, resultado) y los KAT completos, con evidencia de simulación y de SignalTap.
Pruebas negativas: ct corrupto y comprobación de que sale k_rej.
Recursos: LEs, registros, bits de memoria, multiplicadores, de los tres módulos y del conjunto.
Frecuencia: Fmax de cada módulo y del sistema, y la frecuencia de operación elegida.
Latencia: ciclos y tiempo por operación, y su desglose por etapa (el cycles_core frente al total).
Comparación con la literatura: con cuidado. Aclara dispositivo, frecuencia, qué se mide y si incluye el hash y la E/S.
Gráficos útiles: barras de ciclos por etapa, y tabla de recursos por entidad.
7. Análisis y consideraciones
Seguridad:
No hay contramedidas contra canales laterales: ni tiempo constante ni enmascaramiento.
La generación condicional de k_rej hace que el tiempo de decaps dependa de la validez del ct. Eso es observable. Discútelo y explica cuándo sería un problema.
La probabilidad de fallo de decodificación (DFR) y su relación con los parámetros.
El uso de un PRNG externo: de dónde salen seed_kem, m y salt en un sistema real.
Decisiones y compromisos: área frente a latencia, duplicación del sponge, posibilidades de compartir recursos.
Limitaciones: solo HQC-128, plataforma y reloj, y lo que se probó y lo que no.
Amenazas a la validez: el modelo de referencia es la fuente de verdad, así que se validó contra el KAT oficial.
Trabajo futuro: encaps sobre hqc_encrypt, compartir sponge y multiplicador, solapar etapas, otros conjuntos de parámetros, contramedidas, ASIC u otras FPGA.
8. Conclusiones

Una conclusión por objetivo, con el dato que la respalda (por ejemplo, "decaps requiere X ciclos y Y LEs").

Anexos

Tablas de parámetros, interfaces completas de cada módulo, extractos de los KAT, el script de la prueba en placa, asignación de pines, listados de código relevantes y el enlace al repositorio.

Recomendaciones de escritura
Cuenta el proceso con los errores reales. Los problemas que resolviste son material de oro: el manejo de duplicados que difería de la referencia, la corrección de Barrett, el orden de bytes del RS y el RM, la alineación del flujo en el sponge. Cada uno justifica una decisión de diseño que el jurado agradecerá ver razonada.
Figuras: diagramas de bloques y de FSM, diagramas de tiempos de los protocolos, y capturas de ModelSim y de SignalTap con el KAT. Dibuja los diagramas con una herramienta vectorial para que se vean bien al imprimir.
Reproducibilidad: guarda el repositorio con los .vhd, scripts, testbenches generados y versiones de las herramientas. Cita en el documento qué comando reproduce cada resultado.
Números con contexto: siempre ciclos y frecuencia juntos, y qué entra en la medida (con o sin E/S, con o sin hash).
Cita la especificación y las normas oficiales (HQC, FIPS 202, NIST PQC). Verifica cada referencia en la fuente original.