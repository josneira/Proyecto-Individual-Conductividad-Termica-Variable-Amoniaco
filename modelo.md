# Modelo físico y matemático: evaporación isobárica de un líquido criogénico en un tanque vertical
 El modelo original supone conductividades térmicas promedio. Aquí se deja que la conductividad térmica varíe punto a punto:

- en el vapor, $k_V$ depende de la temperatura en cada altura $z$;
- en la pared de perlita, $k_w$ depende de la temperatura en cada posición radial $r$.

Se llama caso base al modelo con conductividades promedio o constantes, y caso modificado al que usa conductividades variables.

## 1. El modelo físico

El modelo describe un tanque de almacenamiento vertical y cilíndrico de un líquido criogénico puro, aislado térmicamente y operado a presión constante. El calor entra desde el ambiente, evapora parte del líquido y el vapor generado (BOG) se retira para que la presión no suba. En este proyecto el fluido es amoníaco y el aislante es perlita. El tanque se divide en tres partes, y cada una se modela distinto:

1. Líquido: saturado y bien mezclado a $T_{sat}$. Solo importa cuánto volumen queda, $V_L(t)$.
2. Vapor: su temperatura cambia con la altura, $T_V(z,t)$.
3. Pared aislante: la temperatura de la parte mojada cambia con el radio, $T_w(r,t)$.

Además de las paredes, el tanque tiene un fondo, donde le entra calor al líquido, y un techo que se considera adiabático.
El modelo se puede ajustar segun los siguientes parametros iniciales según lo que se desee modelar

- la geometría: volumen $V$, relación $l/d_i$ y espesor del aislante $e$;
- el llenado inicial $LF$ y la presión de operación $P$;
- el ambiente: temperatura del aire $T_{env}(t)$ y coeficiente de película exterior $h_{env}$;
- las propiedades del aislante ($k_w$, $\rho_w$, $c_{p,w}$) y los coeficientes de transferencia de calor.

### Supuestos
A continuación se presentan los supuestos sobre los que se basa el modelo
1. Líquido mezclado a $T_{sat}$: La presión es constante y el BOG se retira, así que la interfaz está en equilibrio. Por eso $\rho_L$, $h_L$ y $h_V$ son constantes y todo el calor que llega al líquido evapora masa.
2. Vapor unidimensional en z: En un tanque grande el gas sube casi como un flujo uniforme y los gradientes radiales son pequeños frente a los axiales (Huerta y Vesovic, 2019).
3. $\rho$ y $c_{p}$ para el vapor son uniformes en z, iguales al promedio del perfil, y para la pared se cosnideran constantes
4. Pared 1D radial y de una sola capa efectiva: El espesor del aislante es mucho menor que el radio del tanque  así que el flujo es casi radial. $k_w$ es una conductividad efectiva que agrupa conducción del gas, del sólido y radiación (Ratnakar et al., 2023).
5. Reparto del calor de la pared seca: Una fracción $\eta_w$ baja por la capa límite pegada a la pared y llega directo a la interfaz. El resto calienta el vapor (Huerta y Vesovic, 2025).
6. Techo adiabático, por lo que no se considera que entra calor desde ahí.
7. El vapor parte a $T_{sat}$ y la pared a $T_{env}(0)$.
8. La conductividad térmica del vapor depende solo de $T(z)$ y la de la pared de $T(r)$ 

## 2. Esquema físico

![Esquema físico](figs/Diagrama.drawio.png)

**Figura 1.** (a) Esquema del tanque, sin escala y con la pared exagerada. (b) Perfil de temperatura y de $k_w$ a través de la pared, calculado para LF95 en estado estacionario con la ley lineal de $k_w$ (11 nodos de ejemplo).

Los flujos de calor de la Figura 1a son:

| Flujo | De dónde viene | A dónde va |
|---|---|---|
| $Q_{L,in}$ | Aire → pared mojada | Líquido |
| $Q_b$ | Aire → fondo | Líquido |
| $Q_V$ | Aire → pared seca | Se reparte: fracción $\eta_w$ al líquido ($Q_{w,i}$) y $(1-\eta_w)$ al vapor |
| $Q_{VL}$ | Vapor | Líquido (por la interfaz) |

El calor que llega al líquido se convierte en evaporación. El techo se considera adiabático.

![Diagrama de acoplamiento](figs/diagrama_acoplamiento.png)

**Figura 2.** Orden de cálculo del programa. En cada paso del integrador se calculan en secuencia el líquido, el vapor y la pared.

---

## 3. Modelo físico

### 3.1 Qué se incluye

- Calor desde el aire por la pared mojada, con conducción radial transitoria en la perlita.
- Calor desde el aire por la pared seca hacia el vapor, y por el fondo.
- Evaporación del líquido en la interfaz.
- En el vapor: avance del gas hacia arriba (advección), conducción axial y calentamiento por la pared.
- Calor del vapor hacia el líquido por la interfaz.
- Ciclo diario de la temperatura del aire.
- Propiedades del vapor que dependen de $T$ (CoolProp): $\rho_V$, $c_{p,V}$ y $k_V$.
- **Solo en el caso modificado:** $k_w$ depende de $T$.

### 3.2 Qué se deja fuera

- Convección natural y estratificación en el líquido, y variaciones de presión.
- Gradientes radiales en el vapor.
- Conducción axial en la pared, capa metálica y resistencias de contacto.
- Calor por el techo, radiación solar y humedad de la perlita.

### 3.3 Supuestos

1. **Líquido mezclado a $T_{sat}$.** La presión es constante y el BOG se retira, así que la interfaz está en equilibrio. Por eso $\rho_L$, $h_L$ y $h_V$ son constantes y todo el calor que llega al líquido evapora masa.
2. **Vapor unidimensional en $z$.** En un tanque grande el gas sube casi como un flujo uniforme y los gradientes radiales son pequeños frente a los axiales (Huerta y Vesovic, 2019).
3. **$\rho_V$ y $c_{p,V}$ uniformes en $z$**, iguales al promedio del perfil. Es una simplificación del código original. Solo $k_V$ varía con $z$.
4. **Propiedades del vapor desde CoolProp** (Bell et al., 2014). $k_V$ se evalúa en $T + 10^{-3}$ K, para evitar fallos numéricos sobre la curva de saturación.
5. **Pared 1D radial y de una sola capa efectiva.** El espesor del aislante es mucho menor que el radio del tanque (en LF95, 0.46 m frente a unos 30 m), así que el flujo es casi radial. $k_w$ es una conductividad efectiva que agrupa conducción del gas, del sólido y radiación (Ratnakar et al., 2023).
6. **Coeficientes globales para fondo y pared seca** ($U_L$, $U_V$) y coeficientes de película para la pared mojada ($H_L$ interior, $h_{env}$ exterior). Es una práctica estándar (Bergman et al., 2011).
7. **Reparto del calor de la pared seca.** Una fracción $\eta_w$ (0.70 en LF95) baja por la capa límite pegada a la pared y llega directo a la interfaz. El resto calienta el vapor (Huerta y Vesovic, 2025).
8. **Ambiente con un solo ciclo diario**, sin variación anual.
9. **Techo adiabático.**
10. **$\rho_w$ y $c_{p,w}$ constantes.** Solo $k_w$ depende de $T$.
11. **Condición inicial.** El vapor parte a $T_{sat}$ y la pared a $T_{env}(0)$.
12. **Conductividad siempre positiva.** El código lo verifica antes y después de integrar.

---

## 4. Modelo matemático

El estado del sistema es $\mathbf{y} = [V_L,\ T_{V,i},\ T_{w,j}]$: el volumen de líquido, la temperatura del vapor en cada nodo $z_i$ y la de la pared en cada nodo $r_j$. La coordenada axial $z$ va de 0 (interfaz) a $l_V$ (techo), y la radial $r$ de $r_i = d_i/2$ a $r_o = d_o/2$.

### 4.1 Geometría

$$A_T=\frac{\pi d_i^2}{4},\qquad l=\frac{V}{A_T},\qquad l_L=\frac{V_L}{A_T},\qquad l_V=l-l_L,\qquad A_L=\pi d_o l_L,\qquad A_V=\pi d_o l_V$$

### 4.2 Líquido

La masa evapora a una tasa $B_L$. Con balance de entalpía a presión constante, esa tasa es el calor que llega al líquido dividido por el calor latente $\Delta h_{LV} = h_V - h_L$:

$$B_L=\frac{Q_{L,tot}}{\Delta h_{LV}}\qquad\Rightarrow\qquad \frac{dV_L}{dt}=-\frac{Q_{L,tot}}{\rho_L\,\Delta h_{LV}}$$

El calor que llega al líquido tiene cuatro aportes:

$$Q_{L,tot}=Q_{L,in}+Q_b+Q_{VL}+Q_{w,i}$$

$$Q_{L,in}=k_w(T_{si})\,A_L\left.\frac{\partial T_w}{\partial r}\right|_{r_i},\qquad Q_b=U_L\,A_T\,\big(T_{env}-T_{sat}\big)$$

$$Q_{VL}=k_{V,0}\,A_T\left.\frac{\partial T_V}{\partial z}\right|_{z=0},\qquad Q_{w,i}=\eta_w\,Q_V,\qquad Q_V=U_V\,A_V\,\big(T_{env}-\bar T_V\big)$$

Aquí $T_{si}$ es la temperatura de la cara interior de la pared y $\bar T_V$ es la temperatura media del vapor. Todos los flujos son positivos hacia el líquido.

### 4.3 Vapor

Balance de energía 1D (advección hacia arriba, conducción axial y calentamiento por la pared):

$$\bar\rho_V\,\bar c_{p,V}\left(\frac{\partial T_V}{\partial t}+(v_z-v_{int})\frac{\partial T_V}{\partial z}\right)=\frac{\partial}{\partial z}\!\left(k_V\frac{\partial T_V}{\partial z}\right)+S_{wall}$$

El calentamiento por la pared seca es la parte $(1-\eta_w)$ de $Q_V$, repartida por volumen:

$$S_{wall}=\frac{4\,U_V\,d_o}{d_i^2}\,(1-\eta_w)\,\big(T_{env}-T_V\big)\quad[\text{W m}^{-3}]$$

La velocidad del vapor viene de la evaporación:

$$v_z=\frac{B_{L,0}}{\rho_{V,sat}\,A_T},\qquad B_{L,0}=\frac{Q_{L,in}+Q_b+Q_{w,i}}{\Delta h_{LV}},\qquad v_{int}=v_z\frac{\bar\rho_V}{\rho_L}$$

**Condiciones de borde e inicial.**

$$T_V(0,t)=T_{sat}\ \text{(interfaz)},\qquad \left.\frac{\partial T_V}{\partial z}\right|_{z=l_V}=0\ \text{(techo)},\qquad T_V(z,0)=T_{sat}$$

La temperatura del BOG es la del vapor en el techo, $T_{BOG}=T_V(l_V,t)$.

**Aquí está la modificación del vapor.** Hay dos formas de tratar $k_V$:

| Caso | Conductividad | Término de conducción |
|---|---|---|
| Base (`k_V_avg=True`) | $k_V=\bar k_V(t)$, un promedio uniforme en $z$ | $\bar k_V\,\partial^2T_V/\partial z^2$ |
| Modificado (`k_V_avg=False`) | $k_V(z,t)=k_{CP}(P,T_V(z,t)+10^{-3})$ en cada nodo | $\partial_z(k_V\,\partial_zT_V)$ |

En el caso modificado se discretiza en forma conservativa, con la conductividad en la cara entre nodos calculada como media armónica y la advección contra el flujo (*upwind*):

$$k_{i+1/2}=\frac{2k_ik_{i+1}}{k_i+k_{i+1}},\qquad \frac{dT_i}{dt}=\frac{k_{i+1/2}\frac{T_{i+1}-T_i}{\Delta z}-k_{i-1/2}\frac{T_i-T_{i-1}}{\Delta z}}{\bar\rho_V\bar c_{p,V}\,\Delta z}-(v_z-v_{int})\frac{T_i-T_{i-1}}{\Delta z}+\frac{S_{wall}}{\bar\rho_V\bar c_{p,V}}$$

### 4.4 Pared

Conducción de calor radial en un cilindro, con conductividad que depende de la temperatura:

$$\rho_w\,c_{p,w}\,\frac{\partial T_w}{\partial t}=\frac{1}{r}\frac{\partial}{\partial r}\!\left(r\,k_w(T_w)\,\frac{\partial T_w}{\partial r}\right),\qquad r_i\le r\le r_o$$

**Condiciones de borde** (convección en ambas caras, o condición de Robin):

$$k_w(T_{si})\left.\frac{\partial T_w}{\partial r}\right|_{r_i}=H_L\,(T_{si}-T_{sat}),\qquad k_w(T_{so})\left.\frac{\partial T_w}{\partial r}\right|_{r_o}=h_{env}\,\big(T_{env}-T_{so}\big)$$

**Aire exterior y condición inicial:**

$$T_{env}(t)=\bar T_{day}+\tfrac12\,\Delta T_{day}\,\sin\!\left(\frac{2\pi t}{86\,400\ \text{s}}\right),\qquad T_w(r,0)=T_{env}(0)$$

**Aquí está la modificación de la pared.** Se puede elegir cómo calcular $k_w$:

| Opción (`k_model`) | $k_w$ |
|---|---|
| Caso base (`k_variable=False`) | constante (0.0411 W m⁻¹ K⁻¹ en LF95) |
| `'local'` (caso modificado) | ley lineal en cada nodo: $k_w(T)=k_0\,[1+\beta_w(T-T_{0,w})]$, con $\beta_w=0.0015$ K⁻¹ y $T_{0,w}=298.15$ K |
| `'ratnakar'` (opcional) | correlación de perlita de Ratnakar et al. (2023), abajo |

$$k_e(T)=10^{-3}\left[0.00252\,T+7.98\times10^{-8}\,T^3+\frac{1.243\,T^{0.587}\,P}{0.895\,T+P}\right]\ \text{W m}^{-1}\text{K}^{-1},\qquad P=101\,325\ \text{Pa}$$

La correlación se ajustó entre 167 y 256 K. En LF95 la pared llega a unos 286 K, así que por encima de 256 K se extrapola.

Los flujos de calor en las caras se calculan con la conductividad en esa cara, $k_w(T_{si})$ y $k_w(T_{so})$. En el interior de la pared se usa de nuevo la forma conservativa con media armónica de $k_w$ entre nodos. El flujo en la cara exterior es $Q_{env,w}=-k_w(T_{so})\,A_L\,\partial T_w/\partial r|_{r_o}$, y es negativo cuando entra calor.

### 4.5 BOG y balance de masa

La masa de vapor es $m_V=\bar\rho_V\,(V-V_L)$. Entra $B_L$ desde la interfaz y sale el BOG:

$$\frac{dm_V}{dt}=B_L-\dot m_{BOG}\qquad\Rightarrow\qquad \frac{d}{dt}\Big(\rho_L V_L+\bar\rho_V\,(V-V_L)\Big)=-\dot m_{BOG}$$

La segunda ecuación es el balance de masa de todo el tanque.

### 4.6 Resumen: caso base frente a caso modificado

| Elemento | Caso base | Caso modificado |
|---|---|---|
| $k_w$ | constante | $k_w(T)$ por nodo (lineal o Ratnakar) |
| Pared, interior | forma no conservativa | forma conservativa, $k$ armónica en caras |
| Pared, bordes | $k_w$ constante | $k_w$ evaluada en la cara, cierre iterativo |
| $k_V$ | promedio uniforme en $z$ | $k_V(T)$ por nodo |
| Conducción en el vapor | $\bar k_V\,\partial^2_zT_V$ | $\partial_z(k_V\,\partial_zT_V)$ conservativa |
| Sin cambios | $\rho_V$, $c_{p,V}$, $\rho_w$, $c_{p,w}$, $U_L$, $U_V$, $H_L$, $h_{env}$, $\eta_w$ | igual |

### 4.7 Cómo se resuelve

- Se discretiza en $z$ y en $r$ con malla uniforme (método de líneas). Queda un sistema de ecuaciones diferenciales ordinarias en el tiempo.
- Se integra con `solve_ivp` (Runge-Kutta 4(5), tolerancias relativa y absoluta de $10^{-6}$).
- Las condiciones de borde de Robin de la pared se cierran con una iteración de punto fijo, porque $k_w$ depende de la temperatura en la cara.
- En cada paso, el programa calcula en este orden: volumen de líquido, vapor y pared (Figura 2). Por eso, en $Q_{L,in}$, $Q_{VL}$ y $Q_{w,i}$ se usan las temperaturas del paso anterior.

**Verificación** (tests en `tests/`):

- Con $k_w$ constante, o con $\beta_w=0$, el caso modificado reproduce el caso base.
- La pared estacionaria coincide con la solución analítica (transformada de Kirchhoff).
- El error converge con orden ≈ 2 al refinar la malla.
- Los balances de energía de la pared y del sistema cierran con error menor a 1 %.

---

## 5. Nomenclatura

| Símbolo | Descripción | Unidad |
|---|---|---|
| $V$, $V_L$ | volumen del tanque y del líquido | m³ |
| $d_i$, $d_o$; $r_i$, $r_o$ | diámetro y radio interior y exterior | m |
| $l$, $l_L$, $l_V$ | altura total, de líquido y de vapor | m |
| $A_T$, $A_L$, $A_V$ | sección del tanque, áreas de pared mojada y seca | m² |
| $LF$ | fracción de llenado inicial | – |
| $z$, $r$ | coordenada axial (desde la interfaz) y radial | m |
| $T_{sat}$ | temperatura de saturación (= temperatura del líquido) | K |
| $T_V$, $\bar T_V$ | temperatura del vapor y su media | K |
| $T_w$, $T_{si}$, $T_{so}$ | temperatura de la pared y de sus caras interior y exterior | K |
| $T_{env}$, $\bar T_{day}$, $\Delta T_{day}$ | temperatura del aire, media y rango diarios | K |
| $\rho_L$, $\bar\rho_V$, $\rho_{V,sat}$, $\rho_w$ | densidades | kg m⁻³ |
| $h_L$, $h_V$, $\Delta h_{LV}$ | entalpías y calor latente | J kg⁻¹ |
| $c_{p,V}$, $c_{p,w}$ | capacidades caloríficas | J kg⁻¹ K⁻¹ |
| $k_V$, $\bar k_V$, $k_w$, $k_0$ | conductividades del vapor y de la pared | W m⁻¹ K⁻¹ |
| $\beta_w$, $T_{0,w}$ | pendiente y temperatura de referencia de la ley lineal | K⁻¹, K |
| $P$ | presión (tanque y gas en la perlita) | Pa |
| $H_L$, $h_{env}$ | coeficientes de película interior y exterior | W m⁻² K⁻¹ |
| $U_L$, $U_V$ | coeficientes globales de fondo y pared seca | W m⁻² K⁻¹ |
| $\eta_w$ | fracción del calor de la pared seca que va a la interfaz | – |
| $Q_{L,in}$, $Q_b$, $Q_{VL}$, $Q_V$, $Q_{w,i}$, $Q_{env,w}$ | flujos de calor | W |
| $Q_{L,tot}$ | calor total que llega al líquido | W |
| $S_{wall}$ | calor que la pared seca entrega al vapor, por volumen | W m⁻³ |
| $B_L$, $\dot m_{BOG}$ | tasa de evaporación y flujo de BOG | kg s⁻¹ |
| $v_z$, $v_{int}$ | velocidad del vapor y término de la interfaz | m s⁻¹ |
| $\Delta z$ | distancia entre nodos en $z$ | m |

---

## 6. Limitaciones conocidas

- **Área en $Q_{L,in}$.** El volumen de líquido se integra con el área exterior ($\pi d_o l_L$), pero el posproceso usa la interior ($\pi d_i l_L$). La diferencia es de 1.5 % y explica por qué el balance de masa reconstruido no cierra del todo (≈ 1.1 %).
- **$U_L$ y $U_V$ se calcularon con $k_w$ constante.** En el caso modificado no son totalmente consistentes con $k_w(T)$.
- **Pared seca.** No tiene capacidad térmica: se trata solo con $U_V$.
- **Parámetros sin fuente.** No tienen fuente $\beta_w$, $k_w = 0.0411$, $\eta_w$, $\rho_w$, $c_{p,w}$, $H_L$, $h_{env}$ ni el ciclo de temperatura del aire.
- **Ratnakar a más de 256 K.** La correlación se extrapola en parte de la pared.

---

## 7. Referencias

- Bell, I. H., Wronski, J., Quoilin, S., & Lemort, V. (2014). Pure and pseudo-pure fluid thermophysical property evaluation and the open-source thermophysical property library CoolProp. *Industrial & Engineering Chemistry Research, 53*(6), 2498–2508. https://doi.org/10.1021/ie4033999
- Bergman, T. L., Lavine, A. S., Incropera, F. P., & DeWitt, D. P. (2011). *Fundamentals of heat and mass transfer* (7.ª ed.). Wiley.
- Huerta, F., & Vesovic, V. (2019). A realistic vapour phase heat transfer model for the weathering of LNG stored in large tanks. *Energy, 174*, 280–291.
- Huerta, F., & Vesovic, V. (2025). CryoEvap: An open-source software to simulate the evaporation of cryogenic liquids in vertically orientated storage tanks. *SoftwareX, 30*, 102099. https://doi.org/10.1016/j.softx.2025.102099
- Ratnakar, R. R., Sun, Z., & Balakotaiah, V. (2023). Effective thermal conductivity of insulation materials for cryogenic LH2 storage tanks: A review. *International Journal of Hydrogen Energy, 48*(21), 7770–7793. https://doi.org/10.1016/j.ijhydene.2022.11.130
- Yu, M. H., Tapia, I., Huerta, F., & Vesovic, V. (2026). The effect of varying ambient temperature on the boil-off gas rates during the isobaric storage of liquid ammonia. *Journal of Energy Storage, 170*, 122706.
