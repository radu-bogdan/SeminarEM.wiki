We start by defining a deformation field $x(s)=x+u(x,s)$ with $u(x,0)=0$.
Then we have $x'(s) = u'(s,x)|_{s=0} =: v(x)$.
Moreover, the deformation maps from a reference domain $\widehat\Omega$ to the physical domain $\Omega(s)$, depending on the deformation parameter $s$, via the mapping

$$\begin{align}
x(s) = m_s(\widehat x) := B(s)\widehat x + c(s)
\end{align}$$

We can then derive that

$$\begin{align}
v(x)=x'(s)=B'(s)\widehat x + c'(s) \qquad\Longrightarrow\qquad 
Dv(x) = D(B'(s)m_s^{-1}(\cdot)+c'(s))(x) = B'(s)D(m_s^{-1})(x) = B'(s)B(s)^{-1}x
\end{align}$$

where $D$ denotes the Jacobian.
Let $J(s) = \det B(s)$. Then, just as in the case of the Reynolds transport theorem, we obtain

$$\begin{align}
J'(s) = J(s)\mathrm{div}(v)
\end{align}$$

see [wiki page](https://en.wikipedia.org/wiki/Reynolds_transport_theorem#Form_for_a_material_element) for the proof. Recall that the magnetic flux density $b$ induces the magnetic flux by

$$\begin{align}
\Phi(F) = \int_F b\cdot n
\end{align}$$

While mapping back and forth from the reference domain, this quantity should remain invariant across linearly mapped surfaces. For this, we will utilize the contravariant Piola transformation for $H(div)$ functions to map the $b$ field back and forth.

$$\begin{align*}
\frac{d}{ds} b(s,x(s))\Big|_{s=s} &= \frac{d}{ds}\Big(\frac1{J(s)}B(s)\widehat b(s,\widehat x)\Big)\\
&=\partial_s(J(s)^{-1})B(s)\widehat b(s,\widehat x) + J(s)^{-1}\partial_s B(s)\widehat b(s,\widehat x) + J(s)^{-1} B(s)\partial_s \widehat b(s,\widehat x)\\
&=-J(s)^{-1}J'(s) J(s)^{-1} B(s)\widehat b(s,\widehat x) + J(s)^{-1}\partial_s B(s)B(s)^{-1}B(s)\widehat b(s,\widehat x) + J(s)^{-1} B(s)\partial_s \widehat b(s,\widehat x)\\
&=-b(s,x(s)) \mathrm{div}(v) + Dv(b(x)) + \partial_s b(s,x(s)) \\
&=-b(s,x(s)) \mathrm{div}(v) + (b(s,x(s)) \cdot \nabla)v + \partial_s b(s,x(s))
\end{align*}$$

Define the total magnetic energy

$$\begin{align*}
E(s,b(s,\cdot)) := \int_{\Omega(s)} \rho(\mathrm{curl}\ a(s,x(s))-j(x(s))\cdot a(s,x(s))\ dx(s)
\end{align*}$$

for some density function $\rho$. Then

$$\begin{align*}
\frac{d}{ds}E(s,b(s,\cdot)) &= \frac{d}{ds}\int_{\Omega(s)} \rho(b(s,x(s))\ dx(s) \\
&=\int_{\widehat\Omega}\frac{d}{ds}[\rho(b(s,m_s(\widehat x)) J(s)] d\widehat x \\
&=\int_{\widehat\Omega}\rho(b(s,m_s(\widehat x)) J'(s) d\widehat x + \int_{\widehat\Omega}\rho'(b(s,m_s(\widehat x))\frac{d}{ds} b(s,m_s(\widehat x)) J(s) d\widehat x \\
&=\int_{\Omega}\rho(b(s,x(s))\mathrm{div}(v) \ dx(s) + \int_{\Omega}\rho'(b(s,x(s))[-b(s,x(s)) \mathrm{div}(v) + (b(s,x(s)) \cdot \nabla)v + \partial_s b(s,x(s))]J(s) \ dx(s) \\
&=\int_{\Omega} 
\end{align*}$$


From this, we of course obtain $\frac{d}{ds} b(s,x(s))\Big|_{s=0} = -b(x)\mathrm{div}(v) + (b(x) \cdot \nabla)v + \partial_s b(0,x)$


