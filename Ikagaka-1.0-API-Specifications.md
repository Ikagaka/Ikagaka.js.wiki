# Ikagaka 1.0 API Specifications

Webブラウザで動く伺か互換環境"如何か"はIkagaka1.0仕様に基づいたコンポーネントを組み合わせて開発されています。

# Ikagaka Compornents

* NamedManager API
  * Shell API
  * Balloon API
* NanikaManager API
  * Nanika API
    * Ghost API
    * SakuraScript API
* FileSystem

## Ikagaka NamedManager API
see also: https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Named-API

### Ikagaka Shell API
see also: https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Named-API

### Ikagaka Balloon API
see also: https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Named-API

## Ikagaka Ghost API
see also: https://github.com/Ikagaka/Ghost.js/wiki/Ikagaka-Ghost-API

## Ikagaka FileSystem API

see also: https://github.com/Ikagaka/NarLoader

```typescript
interface NanikaDirectoryObject {
  files: { [filepath]: NanikaFileObject; };
  asArrayBuffer(): { [filepath]: ArrayBuffer; };
  listChildren(): string[];
  addDirectory( dir: NanikaDirectoryObject | { [filepath]: ArrayBuffer; }, options: NanikaDirectoryOptionObject ): NanikaDirectoryObject;
  getDirectory( dirpath: string, options: NanikaDirectoryOptionObject ): NanikaDirectoryObject;
  wrapDirectory( dirpath: string, options: NanikaDirectoryOptionObject ): NanikaDirectoryObject;
  getElements( elempaths: string[], options: NanikaDirectoryOptionObject ): NanikaDirectory;
  removeElements( elempaths: string[], options: NanikaDirectoryOptionObject ): NanikaDirectory;
  hasElement( elempath: string ): boolean;
}

interface NanikaDirectoryOptionObject {
  has_install: booleam;
  has_descript: boolean;
}

interface NanikaFileObject {
  buffer(): ArrayBuffer;
  toString(): string;
}
```