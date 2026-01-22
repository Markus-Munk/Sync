### Opgave 1
Ligningen konverteres til et system af første ordens differentialligninger.
Vi definerer:
$$
\begin{align}
x_{1}(t)&=y(t) \\ \\

x_{2}(t)&=x_{1}'(t)=y'(t) \\ \\

x_{3}(t)&=x_{2}'(t)=y''(t) \\ \\

x_{3}'(t)&=y'''(t)=-3(2-k)y''(t)-9y'(t)-(4+27k)y(t) \\
&=-3(2-k)x_{3}(t)-9x_{2}(t)-(4+27k)x_{1}(t)
\end{align}
$$
Hvor $x_{3}'$ er defineret ud fra system angivet i opgaven.
Hvilket dermed giver os at system fra opgaven kan skrives som:
$$
\begin{bmatrix}
x_{1}' \\
x_{2}' \\
x_{3}'
\end{bmatrix}
=
\begin{bmatrix}
0 & 1 & 0 \\
0 & 0 & 1 \\
-(4+27k) & -9 & -3(2-k)
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2} \\
x_{3}
\end{bmatrix}
$$
Sympy giver os følgende karateristiske polynomium.
![[Pasted image 20250819111818.png]]

Hvor det af sætning 2.41, samt forklaringen angående ulige potenser af $\lambda$ efterfølgende og i eksempel 2.45, ses at polynomiet skal ganges med (-1).
Dermed bliver det karakteriske polynomie:
$$
\lambda^{3}+(6-3k)\lambda^{2}+9\lambda+4+27k
$$
hvor:
$$
\begin{align}
4+27k>0 \hspace{1cm}k>-\frac{4}{27}\\
6-3k>0\hspace{1cm}k<2\\
\end{align}
$$

og hvor $2\times 2$ matricen giver os:
![[Pasted image 20250819112801.png]]

Dermed skal $\boxed{-\frac{4}{27}<k< \frac{25}{27}<2}$ for at systemet er asymptotisk stabilt.
### Opgave 2
#### 2.1
Systemets karakteristiske ligning aflæses i opgave beskrivelsen, hvor det observeres at rødderne er $\{-4,-1\}$ hvor $-1$ har algebraisk multiplicitet på $2$.

Sætning 1.15 (i) kan dermed anvendes til at finde den fuldstændige komplekse løsning til det homogene system.

Vi får dermed:
$$
y(t)=c_{1}e^{-4t}+c_{2}e^{-t}+c_{3}te^{-t}
$$
hvor $c_{1},c_{2},c_{3} \in \mathbb{C}$
#### 2.2
systemet observeres:
$$
y'''+6y''+9y'+4y=u'+u
$$
(hvor $(t)$ undlades at skrives.)

for overføringsfunktionen antages at $u(t)=e^{st}$ og vil løsningen tage formen $y(t)=H(s)e^{st}$.
Metoden anvendt på side 19 kursus bogen, benyttes igen til at udlede følgende:
$$
H(s)=\frac{s+1}{s ^{3}+6s ^{2}+9s+4}
$$
Det bemærkes at nævneren er på identisk form som den ligning angivet i opgaven blot med $s$ istedet for $\lambda$. Dermed:
$$
H(s)=\frac{(s+1)}{(s+4)(s+1)^{2}}=\frac{1}{(s+4)(s+1)}
$$
Idet vi ikke må dividere med $0$ må $s\notin\{-4,-1\}$
Dermed er $\boxed{b=-4}$ og $\boxed{c=-1}$, hvor $s\notin\{-4,-1\}$
#### opg 2.3
Det observeres at $u(t)$ er på formen af en kompleks endelig fourier række. 
Lemma 7.7 kan anvendes dog skal der tages højde for at lemma 7.7 virker på systemer af første ordens differentialligninger. 
Da vi dog kan konvertere vores givet ligning til et system af første ordensligninger foruden det vil påvirke overførselsfunktionen, kan vi anvende lemmaet, uden yderligere ændringer.

Vi aflæser dermed at:
$$
c_{n}=\frac{1}{1+n^{4}}
$$
dermed bliver:
$$
y_{N}(t)=\sum_{n=-N}^{N}\frac{1}{1+n^{4}}H(in)e^{int}
$$
hvor vi indsætter overførsels funktionen i ovenstående. Idet vi ikke skal simplificere udtrykket bliver den fuldstændige løsning blot:
$$
\boxed{y_{N}(t)=\sum_{n=-N}^{N}\frac{1}{1+n^{4}} \frac{1}{(in+4)(in+1)}e^{int}}
$$


### Opgave 3
#### 3.1
følgende udføres vha. definition 6.1 med sympy :
![[Pasted image 20250819124427.png]]
Det ses her at funktionen er lige af sætning 6.6, idet $(b_{n}=0)\forall n\in \mathbb{N}$
Derudover ses det at:
$$
\begin{align}
a_{0}&= \frac{4\pi^{2}}{3} \\
a_{n}&= - \frac{4\cos \pi n}{n^{2}}+ \frac{4\sin \pi n}{\pi n^{3}} \hspace{1cm} \forall n \in \mathbb{N}/\{0\}\\ \\
&=- \frac{4(-1)^{n}}{n^{2}}+ \frac{0}{\pi n^{3}}=- \frac{4(-1)^{n}}{n^{2}} =(-1)^{n} \frac{-4}{n^{2}}
\end{align}
$$
#### 3.2
Det aflæses at funktionen $f$ er kontinuer. Dette ses idet, funktionen blot er et polynomie på det indre af definitionsmængden og idet den i grænserne af definitionsmængden vil gå mod 0.
Dermed kan sætning 6.21 benyttes:
$$
\lvert f(x)-S_{N}(x) \rvert \leq \sum_{n=N+1}^{\infty}(\lvert a_{n} \rvert +\lvert b_{n} \rvert ) =\sum_{n=N+1}^{\infty}\lvert a_{n} \rvert \leq\sum_{n=N+1}^{\infty} \frac{4}{n^{2}}
$$
dermed kan vi aflæse at $\boxed{k=4}$

#### 3.3
Af ovenstående samt eksempel 6.22 fås:
$$
\lvert f(x)-S_{N}(x) \rvert \leq \sum_{n=N+1}^{\infty} \frac{4}{n^{2}}\leq \frac{4}{N}
$$
hvilket medfører at:
$$
N\geq40
$$
