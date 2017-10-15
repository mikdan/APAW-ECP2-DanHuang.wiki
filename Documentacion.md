# Introdución # 
### Gestión de los instructores de curso de interés.

Esta aplicación permitirá crear curso de interés por los instructores y realizar a los instructores que permite con un determinado curso.

### Entities

A continuación presentamos el diagrama de clases del paquete de entidades:

![imagen](https://github.com/mikdan/APAW-ECP2-DanHuang/blob/master/docs/ECP-instructor-course.png)

# API Rest

### crear un nuevo curso POST /course

Admite varios instructors al mismo curso

* Ejemplo: POST/course{course1:5}

| Entrada               |  Respuesta      |  Respuesta sin algún o repetir un mismo| 
| --------------------- | --------------- | -------------------------------------- |
| title de curso: String| CREATED(201)    |  BAD_REQUEST(400)                      |
| creditos de curso: int|                 | {"error":"FieldInvalidException"}      |
|                       |                 | {"error":"CourseExistException"}       |

### Leer un curso GET /course/{id}

* Ejemplo: GET/course/1

| Entrada               |  Respuesta                            |  Respuesta si id no existe ó no entero | 
| --------------------- | ------------------------------------- | -------------------------------------- |
|                       | OK (200)                              |  BAD_REQUEST(400)                      |
|                       | {"id":1,"title":course1,"credits":5}  | {"error":"FieldInvalidException"}      |
|                       |                                       | {"error":"CourseExistException"}       |

### Crear un nuevo instructor POST/instructor 

* Ejemplo: POST/instructor("Juan:Rodriguez:13/oct/2017:1")) 

| Entrada               |  Respuesta      |  Respuesta si id no existe ó no entero | 
| --------------------- | --------------- | -------------------------------------- |
| firstName: String     | CREATED(201)    |  BAD_REQUEST(400)                      |
| lastName: String      |                 | {"error":"FieldInvalidException"}      |
| hireDate: Calendar    |                 | {"error":"instructorIdNotFoundException"}       |
| idCourse:int          |                 | {"error":"CourseExistException"}       |


### Leer instructor GET /instructor/{id}

* Ejemplo: GET/instructor/1

| Entrada               |  Respuesta                            |  Respuesta si id no existe ó no entero | 
| --------------------- | ------------------------------------- | -------------------------------------- |
|                       | OK (200)                              |  BAD_REQUEST(400)                      |
|                       | {"id":1,"firstName":Juan,"lastName":Rodriguez,"hireDate": 13/oct/2017,"idCourse":1}  | {"error":"InstructorIdNotFoundException"}       {"error":"RequestInvalidException"}    |

### Eliminar un instructor DELETE/instructor/{id}

* Ejemplo: DELETE/instructor/{1}

| Entrada               |  Respuesta                            |  
| --------------------- | ------------------------------------- | 
|                       | OK (200)                              | 
|                       | {"id":1,"firstName":Juan,"lastName":Rodriguez,"hireDate": 13/oct/2017}  |
 






