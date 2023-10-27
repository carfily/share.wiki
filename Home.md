`db.getCollection("IPF_BROWSER_DATASOURCE").insert( {`
    `_id: ObjectId("6539b94eca5e2c702eb67077"),`
    `name: "DEV_206",`
    `dbType: "IPF",`
    `connect: "STANDALONE",`
    `addresses: [`
        `{`
            `ip: "10.10.100.22",`
            `port: NumberInt("27017")`
        `}`
    `],`
    `database: "ipf",`
    `env: "DEV",`
    `auth: "BASIC",`
    `state: "Enable",`
    `userName: "livedb_admin",`
    `password: "admin1234",`
    `_class: "com.fa.cim.repository.foundation.browser.struct.entity.DataSourceEntity"`
`} );`