# ❓ FAQ – Perguntas Frequentes

## 🔐 Como funciona a autenticação?

A autenticação é feita via JWT. O usuário envia suas credenciais para o endpoint `/auth/login` e recebe um token que deve ser usado nas requisições protegidas.

---

## 🧪 Como posso rodar o projeto localmente?

Você pode usar Maven:

```bash
./mvnw spring-boot:run
Ou Docker:
docker build -t deliverytech .
docker run -p 8080:8080 deliverytech
