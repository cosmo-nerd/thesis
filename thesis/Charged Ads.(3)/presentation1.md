* Title (0:15)

“Good morning everyone. I’m Rohit Kumar, and this project was done under Professor Binata Panda. I studied the optical properties of a quantum-corrected charged black hole in anti-de Sitter space.”



* Motivation (1:00)

“The Event Horizon Telescope showed that black hole shadows and photon rings can be imaged, and that they are set by the photon sphere. That same photon sphere also controls how a black hole rings after a disturbance, through its quasinormal modes, or QNMs. The QNM pseudospectrum tells us how stable those frequencies are under small perturbations, and studying it for this black hole is my long-term goal.



As a first step, I map out the photon sphere, the critical impact parameter, the Lyapunov exponent and the shadow image as the correction parameter α\_c changes. I also separate what comes from the geometry from what comes from the glowing gas around the black hole.”



* Spacetime geometry (1:00)

“This is a static, spherically symmetric spacetime, so everything is controlled by one function, f of r. It depends on the mass M, the charge Q, the AdS radius l, and the correction parameter α\_c.



The key check is that as α\_c goes to zero, we recover the standard Reissner–Nordström–AdS black hole. So α\_c measures the deviation from that.



I fix M, Q and l, vary α\_c from −0.33 to 1.5, and ask how the photon sphere and the shadow respond. Negative α\_c is only a formal continuation. I include it to see the parameter dependence, not to claim it is physical.”



* Photon sphere and b\_c (1:30)

“Light rays are governed by an effective potential, V\_eff = f over r squared. Its peak is the photon sphere, an unstable circular orbit for light, found from r f-prime = 2f. The impact parameter at that radius is the critical impact parameter b\_c. Rays with b below b\_c fall in, and rays above it escape.



The figure shows the potential for six values of α\_c. There is always a single peak, and as α\_c increases it moves outward and gets lower, so b\_c grows.



The table confirms this. The horizon radius, photon sphere radius, b\_c and the Lyapunov exponent all increase with α\_c. But b\_c over r\_h decreases, to 1.76 at α\_c = 1.5, so b\_c grows more slowly than the horizon.



The Lyapunov exponent is the instability rate of the photon orbit. Together with b\_c, it is what I’ll need for the QNMs.”



* Finite observer in AdS (1:15)

“Now the most important modelling point. In AdS, the metric function grows like r squared over l squared at large radius. So rays with impact parameter larger than about l can never reach large distances.



That means an observer at infinity is not valid. On the left, with the observer placed too far out, you see a sharp cutoff at b ≈ l. That is an AdS artifact, not a shadow.



So I place a static observer at a finite radius, r\_inf = 8.5, which is inside l = 10. Now only rays with b below about 7 reach the observer. On the right, you see the real photon ring at b\_c, and the endpoint at b\_max is just the edge of the observer’s sky.”



* Emission models (1:00)

“To see what this looks like, I need glowing gas. The observed intensity depends on three things: the frequency shift of the light, how strongly the gas emits at each radius, and the path length along the ray. For the main images, the emissivity falls as one over r squared.



I compare two cases. In the first, the gas is static, so there is only gravitational redshift. In the second, the gas falls freely inward, so there is also a Doppler shift. Comparing them separates what comes from the geometry from what comes from the gas.”



Shadow images and results (1:45)

“Here are the images, with static gas on top and infalling gas on the bottom, for α\_c = −0.33 on the left and 1.5 on the right.



First, the bright ring sits at b\_c, and it moves outward as α\_c increases. That is the geometry.



Second, the interior is not completely dark. Captured rays still pick up emission before they reach the horizon, so the dark region is not the horizon itself.



Third, with infalling gas everything is dimmer, but the ring stays in the same place. The brightness of the ring’s logarithmic peak is weighted by f\_ph over f\_s, about 0.28 at α\_c = 0.02, where f\_s is f at the observer radius. I checked this numerically and got 0.278.



So the ring position comes from the geometry, and the brightness comes from the gas.”



* Conclusion and outlook (1:00)

“To summarize. Increasing α\_c enlarges the horizon, the photon sphere, b\_c and the Lyapunov exponent, while b\_c over r\_h falls, to 1.76 at α\_c = 1.5. The ring position is set by the geometry, and the motion of the gas does not move it. A finite observer is essential in AdS. And comparing static and infalling gas separates geometry from emission.



Next, I will compute the QNMs, using the photon sphere values as a starting point, and then the QNM pseudospectrum to test their stability. The final goal is a GPU-accelerated, open-source pseudospectrum code, where anyone can plug in a metric f of r and get the result.”



Thank you (5 sec)

“Thank you. I’m happy to take questions

