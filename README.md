Pewma Games – Plataforma del lanzamiento (EFT CCY0010)

Plataforma de tres capas en AWS (us-east-1) para Pewma Arcade: un balanceador, instancias EC2 con Auto Scaling y una base PostgreSQL Multi-AZ.

Autor: Francisco Pérez

Asignatura: CCY0010 Soluciones Cloud

Prefijo de recursos: pewma-fp

Recursos creados

Red: pewma-fp-vpc (10.0.0.0/16) con 2 subredes públicas y 2 privadas en us-east-1a y us-east-1b, Internet Gateway y tablas de rutas (pública con salida a Internet, privada solo local)

Seguridad: pewma-fp-sg-alb, pewma-fp-sg-app, pewma-fp-sg-db (encadenados por Security Group)

Datos: pewma-fp-db (RDS PostgreSQL Multi-AZ, contraseña en Secrets Manager), pewma-fp-db-subnets

Almacenamiento: pewma-fp-arcade (S3 privado y con versionado, contiene el juego)

Cómputo: pewma-fp-lt (plantilla de lanzamiento), pewma-fp-alb, pewma-fp-tg, pewma-fp-asg (mínimo 2, máximo 4, Target Tracking de CPU al 50 %; instancias pewma-fp-arcade)


enlace para presentacion 

https://canva.link/dpdu58h6tk9vg44
