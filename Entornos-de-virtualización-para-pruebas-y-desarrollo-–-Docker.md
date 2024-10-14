# Los entornos de virtualización

Los entornos de virtualización permiten la creación de versiones virtuales de recursos computacionales, como hardware o sistemas operativos. Existen diversas tecnologías que facilitan la virtualización, como los hipervisores y los contenedores.

## Hipervisor
Un **hipervisor** es un software que se utiliza para ejecutar varias máquinas virtuales en una única máquina física. ([Amazon Web Services](https://aws.amazon.com/es/what-is/hypervisor/))

El ejemplo más conocido de hipervisor es [*VirtualBox*](https://www.virtualbox.org/).

## Contenedor
Un **contenedor** es una unidad de software estándar que empaqueta código y todas sus dependencias, para que las aplicaciones se puedan ejecutar de forma rápida y fiable de un entorno a otro ([Oracle](https://www.oracle.com/mx/cloud/cloud-native/container-registry/what-is-docker/)).

A diferencia de las máquinas virtuales, que requieren un sistema operativo completo para cada instancia, los contenedores de Docker comparten el mismo sistema operativo, lo que los hace más ligeros y rápidos.

![image](https://github.com/user-attachments/assets/c2aaef92-950d-432d-b6cf-4432490af95a)

## ¿Qué es Docker?
**Docker** es una plataforma de código abierto que permite empaquetar aplicaciones y todas sus dependencias en contenedores, facilitando su ejecución en cualquier entorno. Sus ventajas clave incluyen la eficiencia en el uso de recursos y la portabilidad, lo que ha impulsado su adopción en la industria tecnológica.

Los servicios de contenedores o Containers as a Service (CaaS) son servicios gestionados en la nube que administran el ciclo de vida de los contenedores. ([Oracle](https://www.oracle.com/mx/cloud/cloud-native/container-registry/what-is-docker/))

### Imágenes en Docker
En Docker hay algo denominado **imágenes**. Una imagen de Docker es como una plantilla o un "blueprint" que contiene todo lo necesario para ejecutar una aplicación. Estas imágenes incluyen:

- El código de la aplicación.
- Las bibliotecas y dependencias que la aplicación necesita para funcionar.
- Las configuraciones predeterminadas necesarias para ejecutarla. 

![image](https://github.com/user-attachments/assets/f4867527-08a3-4ced-a8c5-3cf47b4139b4)

Docker tiene un repositorio público llamado **Docker Hub**, donde se pueden encontrar miles de imágenes de Java, Python, Ruby, Node.js, o incluso bases de datos como MySQL o PostgreSQL. ([Susnjara & Smalley, 2024](https://www.ibm.com/topics/docker))

![image](https://github.com/user-attachments/assets/104c4d66-aa85-4d71-a8c6-e76d77b16b42)

Entonces, se puede decir que Docker utiliza contenedores, que son como pequeños paquetes que contienen todo lo necesario para que una aplicación funcione, sin importar dónde se ejecute. Esto incluye el código de la aplicación, las bibliotecas y las dependencias. Esto hace que las aplicaciones sean más portátiles y consistentes en diferentes entornos.

## Importancia en pruebas y desarrollo de software
- **Aislamiento**: Permiten crear entornos aislados para desarrollar y probar aplicaciones sin afectar otros sistemas. 
- **Consistencia**: Garantizan que todos los desarrolladores trabajen en entornos idénticos, reduciendo los problemas de "funciona en mi máquina". 
- **Eficiencia de recursos**: Permiten ejecutar múltiples entornos en una sola máquina física. 
- **Reproducibilidad**: Facilitan la recreación de entornos específicos para depuración y pruebas. 
- **Escalabilidad**: Simplifican el proceso de escalar aplicaciones para pruebas de carga. 
- **Seguridad**: Proporcionan un sandbox seguro para probar código potencialmente peligroso

![image](https://github.com/user-attachments/assets/8f3bf787-0a71-436b-8582-50d35094565f)

## Bibliografía
## Bibliografía
- Amazon Web Services. (s.f.). ¿Qué es un hipervisor? Obtenido de https://aws.amazon.com/es/what-is/hypervisor/
- De Feza, I., Arcea, P., Belda, R., & Guerria, J. C. (2021). Uso de contenedores Docker en el entorno educativo. Obtenido de http://ocs.editorial.upv.es/index.php/INRED/INRED2021/paper/viewFile/13800/6468
- León Díaz, J. C. (2023). Aplicación de Docker en la virtualización. Obtenido de https://repository.unad.edu.co/bitstream/handle/10596/59287/jcleondi.pdf?sequence=1&isAllowed=y
- Oracle. (s.f.). ¿Qué es Docker? Obtenido de https://www.oracle.com/mx/cloud/cloud-native/container-registry/what-is-docker/
- Ponsico Martín, J. (2017). Uso de Docker para desarrollo de software. Obtenido de https://upcommons.upc.edu/bitstream/handle/2117/113040/Degree_thesis.pdf?sequence=1
- Román Caballero, A. (2021). Máquinas virtuales, Docker y Kubernetes. Obtenido de https://www.upo.es/cms1/export/sites/upo/moleqla/documentos/Numero43/N43-MoleqlaOtono2021.pdf
- Susnjara, S., & Smalley, I. (2024). What is Docker? Obtenido de https://www.ibm.com/topics/docker
- Yelmo, A. (2023). Desarrollo con Docker: Consejos y mejores prácticas. Obtenido de https://www.arturoyelmo.com/desarrollo-con-docker-consejos-y-mejores-practicas/
