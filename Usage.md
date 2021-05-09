> Let's suppose that you want to create an `exchange` CRUD API 

## Model example

```typescript
interface Exchange{
   id: number;
   value: number; 
   currency: Currency;
}
```

```typescript
interface Currency{
   id: number;
   name: string; 
}
```