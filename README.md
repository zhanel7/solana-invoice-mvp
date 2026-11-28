# Solana Invoice Gateway (Capstone MVP)

Децентрализованный платёжный шлюз на блокчейне Solana (Devnet), позволяющий продавцам выставлять ончейн-инвойсы, а покупателям — оплачивать их в один клик через кошельки Phantom или Solflare.

## Ссылки и адреса (Devnet)
- **Program ID:** `Gu7xt63mKXHKhs5vrnkGo44E5fkGCDw2upWwjbtBeJSo`
- **Solana Explorer:** `https://explorer.solana.com/address/Gu7xt63mKXHKhs5vrnkGo44E5fkGCDw2upWwjbtBeJSo?cluster=devnet`

## Архитектура PDA-аккаунта
Каждый счёт хранится в отдельном PDA-аккаунте, детерминированно вычисляемом по сидам:
- `seeds = [b"invoice", merchant_pubkey, order_id.as_bytes()]`
- Поля структуры `Invoice`: `merchant` (Pubkey), `amount` (u64), `order_id` (String), `is_paid` (bool).

## Как запустить локально
1. Клонировать репозиторий: `git clone https://github.com/zhanel7/solana-invoice-mvp.git`
2. Установить зависимости: `npm install`
3. Запустить фронтенд: `npm run dev`
4. Переключить кошелёк Phantom в режим **Devnet** и открыть `http://localhost:3000`.

