
<img width="710" height="400" alt="image" src="https://github.com/user-attachments/assets/68697734-6a2d-4656-afed-80433e954105" />

# Práctica de cifrado con Noah

En esta práctica trabajé con mi compañero **Noah** utilizando diferentes herramientas de criptografía para entender cómo se pueden proteger los mensajes.

El objetivo era comprobar cómo una persona puede enviar un mensaje cifrado a otra y cómo el receptor puede recuperarlo utilizando la clave correcta.

## Cifrado simétrico

Primero probamos el cifrado simétrico. En este método las dos personas utilizan la misma contraseña para cifrar y descifrar el mensaje.

Ejemplo:

Yo le envío un mensaje a Noah:

Mensaje original:

```
Hola Noah
```

Utilizamos esta clave:

```
1234
```

La aplicación cifra el mensaje y obtenemos un código:

```
A8F92KLM
```

Yo envío a Noah ese código:

```
A8F92KLM
```

Noah introduce la misma contraseña:

```
1234
```

y la aplicación descifra el código y vuelve a mostrar:

```
Hola Noah
```

El problema de este sistema es que tenemos que compartir la contraseña de alguna forma segura.

---

## Cifrado asimétrico

Después probamos el cifrado asimétrico con RSA. En este caso no utilizamos la misma clave, sino dos diferentes:

- Una clave pública para cifrar.
- Una clave privada para descifrar.

Ejemplo:

Noah me pasa su clave pública.

Yo escribo el mensaje:

```
Hola Noah
```

Utilizo su clave pública y obtengo:

```
X7F82L9P
```

Le envío ese código a Noah.

Noah utiliza su clave privada y consigue recuperar el mensaje original:

```
Hola Noah
```

Aunque otra persona vea el código enviado, no podrá leerlo porque no tiene la clave privada.

---

## Conclusión del trabajo

Con esta práctica aprendimos junto con Noah que existen diferentes formas de proteger información.

El cifrado simétrico es más sencillo y rápido, pero necesita compartir una contraseña. En cambio, el cifrado asimétrico es más seguro porque utiliza una clave pública y otra privada.

También comprobamos que las funciones hash sirven para comprobar que un archivo o mensaje no ha sido modificado.

## Las páginas usadas para elaborar este trabajo son:
https://hashes.com/es/generate/has

https://cifraronline.com/

https://0x0bee.com/es-ES/tools/rsa

