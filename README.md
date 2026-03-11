# Supabase — Momento TI

---

## O que é?

Supabase é uma plataforma que entrega tudo que um backend precisa(banco de dados, login de usuários, armazenamento de arquivos e atualizações em tempo real) já configurado e pronto pra usar.

A ideia é simples: você foca no produto, não na infraestrutura.

---

## Por que isso importa?

Montar um backend do zero é trabalhoso. Antes de escrever uma linha da funcionalidade em si, você já precisaria:

- Configurar e hospedar um banco de dados
- Criar rotas de API para acessar esses dados
- Implementar login, senha, sessão, token...
- Configurar onde guardar arquivos de upload
- Se quiser dados em tempo real, montar mais uma camada por cima

O Supabase resolve tudo isso de uma vez, com uma interface visual boa e um código simples no frontend.

---

## Sem Supabase vs Com Supabase

### Login de usuário

#### Sem Supabase

```javascript
app.post('/register', async (req, res) => {
  const { email, password } = req.body

  const existing = await pool.query(
    'SELECT id FROM users WHERE email = $1', [email]
  )
  if (existing.rows.length > 0) {
    return res.status(400).json({ error: 'Email já cadastrado' })
  }

  const hashedPassword = await bcrypt.hash(password, 10)

  const result = await pool.query(
    'INSERT INTO users (email, password) VALUES ($1, $2) RETURNING id',
    [email, hashedPassword]
  )

  const token = jwt.sign(
    { userId: result.rows[0].id },
    process.env.JWT_SECRET,
    { expiresIn: '7d' }
  )

  res.json({ token })
})

// E ainda faltaria: rota de login, rota de logout,
// renovação de sessão, recuperação de senha...
```

#### Com Supabase

```javascript
import { createClient } from '@supabase/supabase-js'
const supabase = createClient(SUPABASE_URL, SUPABASE_KEY)

// Registrar
await supabase.auth.signUp({ email, password })

// Entrar
await supabase.auth.signInWithPassword({ email, password })

// Login com Google, GitHub, etc.
await supabase.auth.signInWithOAuth({ provider: 'google' })
```

Confirmação de email, sessão e recuperação de senha já vêm junto.

---

### Buscar dados do banco

#### Sem Supabase

```javascript
// No servidor: criar e expor uma rota de API
app.get('/products', autenticacaoMiddleware, async (req, res) => {
  try {
    const { rows } = await pool.query(
      'SELECT * FROM products WHERE active = true ORDER BY created_at DESC'
    )
    res.json(rows)
  } catch (err) {
    res.status(500).json({ error: err.message })
  }
})

// No frontend: chamar essa rota
const response = await fetch('/api/products', {
  headers: { Authorization: `Bearer ${token}` }
})
const products = await response.json()
```

#### Com Supabase

```javascript
// Direto no frontend, sem precisar criar rota de API
const { data: products } = await supabase
  .from('products')
  .select('*')
  .eq('active', true)
  .order('created_at', { ascending: false })
```

A API é gerada automaticamente a partir do banco. cria-se a tabela, já consegue consultar.

---

### Dados em tempo real

#### Sem Supabase

```javascript
// Você precisaria de uma lib de WebSocket (ex: Socket.io),
// configurar no servidor, e ainda assim ficaria fazendo
// consultas repetidas no banco pra "simular" tempo real

setInterval(async () => {
  const { rows } = await pool.query('SELECT * FROM products')
  socket.emit('products-update', rows)
}, 2000) // verifica a cada 2 segundos — longe do ideal
```

#### Com Supabase

```javascript
// Ouve mudanças no banco em tempo real, de verdade
supabase
  .channel('products')
  .on('postgres_changes', { event: '*', table: 'products' }, (payload) => {
    console.log('Algo mudou:', payload)
  })
  .subscribe()
```

Quando alguém insere, edita ou remove um registro, todos que estão ouvindo recebem na hora.

---

### Upload de arquivos

#### Sem Supabase

```javascript
// Normalmente você usaria S3 da AWS:
// criar conta, configurar bucket, gerenciar permissões,
// gerar URLs temporárias, salvar o caminho no banco...

const command = new PutObjectCommand({
  Bucket: 'meu-bucket',
  Key: `avatars/${userId}.jpg`,
})
const uploadUrl = await getSignedUrl(s3, command, { expiresIn: 3600 })
// Depois fazer o upload pra essa URL, salvar no banco, etc.
```

#### Com Supabase

```javascript
// Upload
await supabase.storage
  .from('avatars')
  .upload(`${userId}.jpg`, arquivo)

// Pegar o link público
const { data } = supabase.storage
  .from('avatars')
  .getPublicUrl(`${userId}.jpg`)
```

---

## Principais vantagens

**Velocidade** — Do zero a um backend funcional em poucas horas. Sem configurar servidor, sem subir infraestrutura.

**Banco de dados real** — Por baixo é PostgreSQL, o banco relacional mais usado no mundo. Você não está preso num banco proprietário ou com funcionalidades cortadas.

**Open source** — O código é aberto. Se um dia quiser sair do serviço deles e hospedar na sua própria infraestrutura, é possível.

**Interface visual** — Tem um painel web onde você gerencia banco, usuários, arquivos e logs. Útil pra quem não quer ficar só no terminal.

**Plano gratuito generoso** — Dá pra rodar projetos reais sem pagar nada no começo: 500MB de banco, 1GB de arquivos, 50 mil usuários ativos por mês.

---

## Como começar

### 1. Criar o projeto
Acesse [supabase.com](https://supabase.com), crie uma conta e suba um projeto novo.

### 2. Instalar o SDK
```bash
npm install @supabase/supabase-js
```

### 3. Conectar no código
```javascript
// lib/supabase.js
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_KEY
)
```

As chaves ficam no painel do projeto, em **Settings → API**.

### 4. Usar
```javascript
import { supabase } from './lib/supabase'

// Login
await supabase.auth.signInWithPassword({ email, password })

// Buscar dados
const { data } = await supabase.from('tabela').select('*')

// Upload
await supabase.storage.from('bucket').upload('caminho', arquivo)
```

---

## Links úteis

- [supabase.com](https://supabase.com)
- [Documentação](https://supabase.com/docs)
- [GitHub](https://github.com/supabase/supabase)

