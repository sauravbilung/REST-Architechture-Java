Different ways of parsing json data :

1. POJO mapping (Recommend for structured data)
   ➡️ Pros: Type-safe, clean, IDE-friendly
   ➡️ Cons: Requires creating classes
2. Tree Model parsing (using JsonNode)—Best when structure is dynamic, nested, or partially needed.
   ➡️ Pros: No POJO needed, works well for flexible/dynamic JSON
   ➡️ Cons: Not type-safe, a bit verbose
3. Map-based Parsing (Map<String, Object>)-Best when structure is flat and you want quick access.
   ➡️ Pros: Simple, flexible
   ➡️ Cons: Manual casting, unsafe for nested data

🔧 When to use what?

| Use Case                       | Recommended Approach      |
| ------------------------------ | ------------------------- |
| Known and fixed schema         | ✅ POJO                    |
| Dynamic or partial JSON access | ✅ Tree Model (`JsonNode`) |
| Quick flat key-value parsing   | ✅ Map                     |
