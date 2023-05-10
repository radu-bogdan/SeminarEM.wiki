We start by defining a deformation field $x(s)=x+u(x,s)$ with $u(x,0)=0$.
Then we have $x'(s) = u'(s,x)|_{s=0} =: v(x)$.
Moreover, the deformation maps from a reference domain $\widehat\Omega$ to the physical domain $\Omega(s)$, depending on the deformation parameter $s$, via the mapping

$$\begin{align}
x(s) = m_s(\widehat x) := B(s)\widehat x + c(s)
\end{align}$$

We can then derive that

$$\begin{align}
v(x)=x'(s)=B'(s)\widehat x + c'(s) \qquad\Longrightarrow\qquad 
Jv(x) = J(B'(s)m_s^{-1}(\cdot)+c'(s))(x) = B'(s)J(m_s^{-1})(x) = B'(s)B(s)^{-1}x
\end{align}$$

Let $J(s) = \det B(s)$. Then, just as in the case of the Reynolds transport theorem, we obtain

$$\begin{align}
J'(s) = J(s)\mathrm{div}(v)
\end{align}$$

Recall that the magnetic flux density $b$ induces the magnetic flux by

$$\begin{align}
\Phi_F = \int_F b\cdot n
\end{align}$$

While mapping back and forth from the reference domain, this quantity should remain invariant across linearly mapped surfaces. For this, we will utilize the contravariant Piola transformation for $H(div)$ functions.



