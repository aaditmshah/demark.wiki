This is the API reference of the [`@demark/parser`](https://www.npmjs.com/package/@demark/parser) package.

# Parser API

<details>
<summary><strong>Type <code>Stream&lt;A&gt;</code></strong></summary>

<br/>`Stream<A>` represents a non-empty array with elements of type `A`.

**Type Declaration**

```typescript
type Stream<A> = [A, ...A[]];
```
</details>

<details>
<summary><strong>Type <code>Data</code></strong></summary>

<br/>`Data` represents some textual content or a nested tag group of a tag.

**Type Declaration**

```typescript
type Data = string | TaggedContentGroup;
```
</details>

<details>
<summary><strong>Type <code>Content</code></strong></summary>

<br/>`Content` represents the content of a tag, i.e. everything between the curly brackets of some tagged content.

**Type Declaration**

```typescript
type Content = Stream<Data>;
```
</details>

<details>
<summary><strong>Interface <code>TaggedContent</code></strong></summary>

<br/>`TaggedContent` represents tags such as `\link{anchor text}` or `~href{https://en.wikipedia.org/wiki/Anchor_text}`.

**Type Declaration**

```typescript
interface TaggedContent {
  tag: string;
  content: Content;
}
```
</details>

<details>
<summary><strong>Type <code>TaggedContentGroup</code></strong></summary>

<br/>`TaggedContentGroup` represents tag groups such as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.

**Type Declaration**

```typescript
type TaggedContentGroup = Stream<TaggedContent>;
```
</details>

<details>
<summary><strong>Function <code>parse</code></strong></summary>

<br/>The `parse` function parses a Demark file into an AST.

**Type Declaration**

```typescript
const parse: (bytes: Uint8Array) => TaggedContentGroup;
```

**Usage**

```typescript
import { readFile } from "node:fs/promises";
import { inspect } from "node:util";
import * as dm from "@demark/parser";

const main = async () => {
  const bytes = await readFile("./path/to/example.dm");
  const result = dm.parse(bytes);
  console.log(inspect(result, false, null, true));
};

main().catch((error) => {
  console.error(inspect(error, false, null, true));
});
```
</details>

# Decoder API

<details>
<summary><strong>Interface <code>State&lt;T&gt;</code></strong></summary>

<br/>`State<T>` represents the internal state of a decoder.

**Type Declaration**

```typescript
interface State<T> {
  array: T[];
  index: number;
}
```
</details>

<details>
<summary><strong>Interface <code>Result&lt;T, A&gt;</code></strong></summary>

<br/>`Result<T, A>` represents the return value of a decoder.

**Type Declaration**

```typescript
interface Result<T, A> {
  state: State<T>;
  value: A;
}
```
</details>

<details>
<summary><strong>Type <code>Decoder&lt;T, A&gt;</code></strong></summary>

<br/>`Decoder<T, A>` represents a decoder which tries to decode arrays of type `T[]` into a value of type `A`.

**Type Declaration**

```typescript
type Decoder<T, A> = (state: State<T>) => Result<T, A>;
```
</details>

<details>
<summary><strong>Type <code>Decoders&lt;T, A&gt;</code></strong></summary>

<br/>`Decoders<T, A>` represents an array of decoders. For example, `Decoders<T, [A, B, C]>` is equivalent to `[Decoder<T, A>, Decoder<T, B>, Decoder<T, C>]`.

**Type Declaration**

```typescript
type Decoders<T, A> = {
  [K in keyof A]: Decoder<T, A[K]>;
};
```
</details>

<details>
<summary><strong>Function <code>pure</code></strong></summary>

<br/>The `pure` function returns a pure decoder. A pure decoder always succeeds with the given input value. It also doesn't modify the internal state.

**Type Declaration**

```typescript
const pure: <A>(value: A) => <T>(state: State<T>) => Result<T, A>;
```
</details>

<details>
<summary><strong>Function <code>map</code></strong></summary>

<br/>The `map` function combines one or more decoders and transforms their results.

**Type Declaration**

```typescript
const map: <T, A, B extends unknown[], C>(morphism: (value: A, ...values: B) => C, firstDecoder: Decoder<T, A>, ...restDecoders: Decoders<T, B>) => Decoder<T, C>;
```

**Usage**

In the following example, we combine the decoders for `\link{anchor text}` and `~href{https://en.wikipedia.org/wiki/Anchor_text}` and transform the results into a `Link` object.

```typescript
import * as dm from "@demark/parser";

interface Link {
  anchor: string;
  href: string;
}

const createLink = (anchor: string, href: string): Link => ({ anchor, href });

const link = dm.group(
  dm.map(
    createLink,
    dm.tagged("link", dm.text),
    dm.tagged("href", dm.text)
  )
);

export { link };
```
</details>

<details>
<summary><strong>Function <code>alt</code></strong></summary>

<br/>The `alt` function returns the union of two or more decoders.

**Type Declaration**

```typescript
const alt: <T, A, B extends Stream<unknown>>(firstDecoder: Decoder<T, A>, ...restDecoders: Decoders<T, B>) => Decoder<T, A | B[number]>;
```

**Usage**

The following `content` decoder matches either some text or `\code{some code}`.

```typescript
import * as dm from "@demark/parser";

const content = dm.alt(dm.text, dm.group(dm.tagged("code", dm.text)));

export { content };
```
</details>

<details>
<summary><strong>Function <code>bind</bind></strong></summary>

<br/>The `bind` enables monadic decoding, i.e. chaining decoders where the second decoder depends upon the result of the first decoder.

**Type Declaration**

```typescript
const bind: <T, A, B>(decoder: Decoder<T, A>, arrow: (value: A) => Decoder<T, B>) => Decoder<T, B>;
```
</details>

<details>
<summary><strong>Interface <code>Kleene&lt;T, A&gt;</code></strong></summary>

<br/>`Kleene<T, A>` represents two decoders. First, a decoder which is repeated one or more times, i.e. Kleene plus. Second, a decoder which is repeated zero or more times, i.e. Kleene star.

**Type Declaration**

```typescript
interface Kleene<T, A> {
    plus: Decoder<T, Stream<A>>;
    star: Decoder<T, A[]>;
}
```
</details>

<details>
<summary><strong>Function <code>kleene</code></strong></summary>

<br/>The `kleene` functions returns two decoders. First, a decoder which repeats the input decoder one or more times, i.e. Kleene plus. Second, a decoder which repeats the input decoder zero or more times, i.e. Kleene star.

**Type Declaration**

```typescript
const kleene: <T, A>(decoder: Decoder<T, A>) => Kleene<T, A>;
```
</details>

<details>
<summary><strong>Function <code>some</code></strong></summary>

<br/>The `some` function returns a decoder which repeats the input decoder one or more times.

**Type Declaration**

```typescript
const some: <T, A>(decoder: Decoder<T, A>) => Decoder<T, Stream<A>>;
```
</details>

<details>
<summary><strong>Function <code>many</code></strong></summary>

<br/>The `many` function returns a decoder which repeats the input decoder zero or more times.

**Type Declaration**

```typescript
const many: <T, A>(decoder: Decoder<T, A>) => Decoder<T, A[]>;
```
</details>

<details>
<summary><strong>Function <code>decode</code></strong></summary>

<br/>The `decode` function runs the input decoder on the input value.

**Type Declaration**

```typescript
const decode: <T, A>(decoder: Decoder<T, A>, array: T[]) => A;
```
</details>

<details>
<summary><strong>Decoder <code>text</code></strong></summary>

<br/>The `text` decoder matches some text within curly brackets. For example, it matches `some code` within `\code{some code}`.

**Type Declaration**

```typescript
const text: Decoder<Data, string>;
```
</details>

<details>
<summary><strong>Function <code>group</code></strong></summary>

<br/>The `group` function converts tagged content decoders into a tagged content group decoder.

**Type Declaration**

```typescript
const group: <A>(decoder: Decoder<TaggedContent, A>) => Decoder<Data, A>;
```
</details>

<details>
<summary><strong>Function <code>tagged</code></strong></summary>

<br/>The `tagged` function matches some tagged content with the given tag name and matching the given content schema.

For example, `dm.tagged("code", dm.text)` matches `\code{some code}` or `~code{some code}`.

**Type Declaration**

```typescript
const tagged: <A>(id: string, decoder: Decoder<Data, A>) => Decoder<TaggedContent, A>;
```
</details>
