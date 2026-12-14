---
name: nuevo-comando
description: Implementa un comando de la CLI brdx exactamente como lo especifica la guía docs/brdx-cli-modulos.md
argument-hint: comando de la guía, por ejemplo "brdx sources add" o "brdx index"
agent: agent
---

Implementa el comando **${input:comando:comando de la guía, por ejemplo brdx sources add}** de brdx.

1. Busca su sección en [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md) y léela entera: qué hace, sintaxis, tabla de parámetros (valores posibles y por defecto), salidas, códigos de salida, ejemplos y "situaciones frecuentes". Lee también las secciones 2.1 a 2.7 (invocación, carpetas, opciones globales, IDs, salidas, configuración, estados y códigos) y el apéndice A.
2. Ubica el comando en [docs/plan.md](../../docs/plan.md) para saber qué hito lo pide y con qué criterios.
3. Implementa siguiendo `.github/instructions/cli.instructions.md`:
   - nombre, subcomandos y opciones idénticos a la guía; valores validados; valores por defecto iguales;
   - opciones globales, `--json` con modelo estable y `--detach` si es un comando largo;
   - registro de la corrida (`C-NNNN`) y de sus eventos de seguimiento si corresponde;
   - salidas en la carpeta que indica la sección 2.5, sin sobrescribir nada;
   - códigos de salida de la sección 2.7; los problemas del código analizado, de un modelo o de una fuente son pendientes (código 3), nunca un error.
4. Si el trabajo pesado corresponde a los workers, la CLI solo encola y sigue el avance.
5. Pruebas: cada opción, cada valor inválido (código 2), configuración inválida (código 5), el caso con pendientes (código 3), el contrato de `--json` y, si aplica, una prueba de inyección de fallas.
6. Si la guía es ambigua o le falta algo, no lo inventes: propón el cambio y regístralo en `docs/decisiones/`.

Al final, muestra un ejemplo de uso real con su salida y actualiza el plan.
