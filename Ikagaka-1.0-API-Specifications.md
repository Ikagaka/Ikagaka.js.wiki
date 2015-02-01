# Ikagaka 1.0 API Specifications

Webブラウザで動く伺か互換環境"如何か"はIkagaka1.0仕様に基づいたコンポーネントを組み合わせて開発されています。

このコンポーネントを再利用することで、例えば"如何か"と同じ描画エンジンを利用したシェルエディタや、ベースウェアと連帯した栞エディタなどの開発が容易になります。

また、このコンポーネント仕様と互換のコンポーネントに切り替えることで、従来のシェル描画エンジンからMMDやSVGを利用したシェル描画エンジンの利用も想定しています。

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

## Ikagaka Storage API
see also: https://github.com/Ikagaka/NanikaStorage
see also: https://github.com/Ikagaka/NarLoader

```typescript
interface NanikaStorageObject {
  ghost( dirpath: string, directory?: NanikaDirectoryObject, merge?: boolean ): Promise<NanikaDirectoryObject>;
  base_profile(profile?: BaseProfileObject): Promise<BaseProfileObject>;
  ghosts(): Promise<string[]>;
  shells( dirpath: string ): Promise<string[]>;
  ghost_names(): Promise<string[]>;
  ghost_name( dirpath: string ): Promise<string[]>;
  shell_name( dirpath: string, shellpath: string ): Promise<string[]>;
}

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