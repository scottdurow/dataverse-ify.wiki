From your terminal of choice:

```
mkdir quick-cdsify
cd quick-cdsify
npm init
tsc --init
mkdir src
npm install --save-dev @types/xrm
npm install --save cdsify
```

Now you need to auth against CDS using:
```
npx node-cds-auth [environment]
```
E.g.
```
npx node-cds-auth contosoorg.crm.dynamics.com
```

Now you can generate your types
```
npx cdsify-gen init
```

Follow the instructions - you can select the entities/actions/functions to include in the config

Now open VSCode:
```
Code .
```
You'll want to update your tsconfig to be similar to:

```
{
	"compilerOptions": {
		"target": "es6",
		"module": "commonjs",
		"moduleResolution": "node",
		"lib": [
			"es2015",
			"dom"
		],
		"rootDir": "src",
		"outDir": "lib",
		"strict": true,
		"alwaysStrict": true,
		"strictFunctionTypes": true,
		"strictNullChecks": true,
		"strictPropertyInitialization": true,
		"forceConsistentCasingInFileNames": true,
		"noImplicitAny": true,
		"noImplicitReturns": true,
		"noImplicitThis": true,
		"noFallthroughCasesInSwitch": true,
		"noUnusedLocals": true,
		"noUnusedParameters": true,
		"emitDecoratorMetadata": true,
		"experimentalDecorators": true,
		"downlevelIteration": true,
		"declaration": true,
		"sourceMap": true,
		"pretty": true
	}
}
```

You can now start to write code using the `XrmContextCdsServiceClient` like:
```
try {
  const cdsServiceClient = new XrmContextCdsServiceClient(Xrm.WebApi);

  const contact1 = {
    logicalName: contactMetadata.logicalName,
    firstname: "Jazzy",
    lastname: "Jeff",
  } as Contact;

  // Create contact
  contact1.id = await cdsServiceClient.create(contact1);

  // Create Account - notice primarycontactid is a simple EntityReference
  const account1 = {
    logicalName: accountMetadata.logicalName,
    name: "Contoso",
    primarycontactid = Entity.toEntityReference(contact1);
  } as Account;

  account1.id = await cdsServiceClient.create(account1);

  // Retreive Account (notice enum AccountAttributes)
  const accountRetrieved = (await cdsServiceClient.retrieve(accountMetadata.logicalName, account1.id, [
        AccountAttributes.PrimaryContactId,
      ])) as Account;
}
} catch (ex) {
  ...
}

```
For an example of a webpack configuration, check out a sample template repo [cdsify-jswebresource-template](https://github.com/scottdurow/cdsify-jswebresource-template)

If you don't want to use the XrmContextCdsServiceClient - that's fine you can just use the [cdsify methods to transform the raw WebApi request/responses](https://github.com/scottdurow/cdsify/wiki/Using-cdsify-without-CdsServiceClient).


