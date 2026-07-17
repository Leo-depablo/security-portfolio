# [RELLENAR: Nombre de la máquina o reto]

> **Plantilla.** Copia este archivo a `proyectos/ctf/nombre-maquina.md` y
> rellénalo. Borra todas las citas de instrucciones (como esta) antes de
> publicar. Antes de empezar: **confirma que la máquina está retirada.**

|  |  |
| --- | --- |
| **Plataforma** | [RELLENAR: HackTheBox / TryHackMe / Laboratorio propio] |
| **Estado** | [RELLENAR: Retirada el mes/año — obligatorio si es HTB] |
| **Dificultad** | [RELLENAR] |
| **Sistema operativo** | [RELLENAR] |
| **Fecha de resolución** | [RELLENAR] |
| **Temas** | [RELLENAR: ej. `web`, `sqli`, `sudo-misconfig`, `linux`] |

## Resumen

[RELLENAR: 3–5 líneas. Cuenta la cadena completa de compromiso sin comandos,
como se la explicarías a alguien en una entrevista. Ej. "El acceso inicial vino
de un formulario de login vulnerable a inyección SQL que permitía volcar los
hashes de usuarios. Uno era reutilizado en SSH. La escalada aprovechaba un
binario con permiso sudo sin contraseña que permitía escapar a una shell."]

**Cadena de ataque:** [RELLENAR: A → B → C, en una línea]

---

## Reconocimiento

> Qué hay ahí fuera. Superficie de ataque, sin tocar nada todavía.

### Escaneo inicial

```bash
[RELLENAR: comando]
```

```
[RELLENAR: salida relevante — recórtala. Pegar 200 líneas de Nmap no demuestra
nada; enseñar que sabes cuáles son las 5 que importan, sí.]
```

### Qué me dice esto

[RELLENAR: **La sección más importante de la fase.** No repitas la salida en
prosa. Interpreta: qué puertos llaman la atención y por qué, qué versiones
parecen antiguas, qué combinación sugiere una tecnología concreta. Tus hipótesis
iniciales van aquí.]

---

## Enumeración

> Profundizar en cada servicio interesante hasta encontrar un punto de entrada.

### [RELLENAR: Servicio / puerto — ej. HTTP (80)]

```bash
[RELLENAR: comando]
```

[RELLENAR: qué encontraste y qué significa]

### [RELLENAR: Otro servicio]

[RELLENAR]

### Callejones sin salida

> No te saltes esta sección. Un write-up donde todo sale a la primera es
> ficción, y quien te entreviste lo sabe. Enseñar qué descartaste y **por qué**
> demuestra criterio; es lo que separa un write-up de una lista de comandos.

- [RELLENAR: qué probaste, por qué parecía prometedor y por qué no era viable]

### Vector de entrada identificado

[RELLENAR: qué encontraste y por qué era la vía más prometedora frente a las demás]

---

## Explotación

> Del descubrimiento al acceso.

### La vulnerabilidad

[RELLENAR: Explica el fallo **conceptualmente** antes de explotarlo. ¿Qué error
cometió el desarrollador o el administrador? Si no puedes explicarlo sin
mencionar la herramienta, todavía no lo entiendes del todo.]

### Explotación paso a paso

```bash
[RELLENAR: comando o payload]
```

[RELLENAR: qué hace exactamente y por qué funciona. Si usaste un exploit
público, explica qué hace por dentro — usarlo a ciegas no es un logro.]

### Acceso conseguido

```
[RELLENAR: prueba del acceso — ej. salida de `id` o `whoami`]
```

**Usuario obtenido:** [RELLENAR] · **Nivel de privilegio:** [RELLENAR]

> ⚠️ No publiques flags. No aportan nada técnico y estropean el reto a quien lo
> esté haciendo.

---

## Escalada de privilegios

### Enumeración post-explotación

```bash
[RELLENAR: qué buscaste y con qué]
```

[RELLENAR: qué reveló]

### El fallo

[RELLENAR: la configuración incorrecta o vulnerabilidad concreta que permite
elevar privilegios, explicada conceptualmente]

### Explotación

```bash
[RELLENAR]
```

```
[RELLENAR: prueba de privilegios elevados]
```

**Usuario final:** [RELLENAR: root / SYSTEM / Administrator]

---

## Mitigación

> El giro de perspectiva: ya sabes cómo se rompe, ahora demuestra que sabes
> arreglarlo. Para un puesto de defensa esta sección pesa más que la explotación.

| Fallo | Mitigación | Prioridad |
| --- | --- | --- |
| [RELLENAR: el fallo concreto] | [RELLENAR: corrección específica y accionable, no "aplicar parches"] | [RELLENAR: Alta/Media/Baja] |
| [RELLENAR] | [RELLENAR] | [RELLENAR] |

### Detección

[RELLENAR: ¿Qué habría visto un defensor? Qué entrada de log, qué patrón de
tráfico, qué alerta. Si sabes escribir la regla (Sigma, Suricata, KQL), inclúyela
— pocos write-ups llegan hasta aquí y es exactamente lo que diferencia el tuyo.]

---

## Lecciones aprendidas

> **La razón de ser del write-up.** Si un reclutador solo lee una sección, será
> esta. Sé concreto y honesto: qué NO sabías antes de empezar.

### Qué aprendí

- [RELLENAR: técnico concreto. Ej. "Hasta ahora usaba `sudo -l` por costumbre
  sin entender que GTFOBins no es una lista de exploits, sino un catálogo de
  funcionalidades legítimas que se vuelven peligrosas según el contexto."]
- [RELLENAR: otro aprendizaje]

### Qué haría distinto

- [RELLENAR: ej. "Perdí dos horas fuzzeando directorios cuando el vector estaba
  en un subdominio que un escaneo de DNS habría revelado en cinco minutos. Ahora
  enumero subdominios antes que directorios."]

### Conceptos para profundizar

- [RELLENAR: qué te quedaste con ganas de entender mejor]

---

## Referencias

- [RELLENAR: documentación oficial, CVE, artículo que te ayudó]
