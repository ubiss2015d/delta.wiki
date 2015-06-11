Welcome to the delta wiki!


# Code for displaying a billboard
`var ent;

__init__ : function()
    {
    // ...
    ent = Tundra.scene.createLocalEntity(["Name", "Placeable", "Billboard"]);
    // ent.component("Billboard"
    ent.component("Name").value = "test_billboard";
    //ent.component("Placeable").transform.pos = Tundra.plugins.meshmoonGeo.coordinates.latLonToWorldPosition(65.013439, 25.466228);
    var poz = Tundra.plugins.meshmoonGeo.coordinates.latLonToWorldPosition(65.013439, 25.466228);
    ent.component("Billboard").height = 150.0;
    ent.component("Billboard").width = 150.0;
    ent.component("Placeable").setPosition(poz.x, 150.0, poz.z);
    ent.component("Billboard").materialRef = "https://cdn2.colorlib.com/wp/wp-content/uploads/sites/2/2014/02/Olympic-logo.png";

    Tundra.frame.onPreRender(this, this.onPreRender);
},

onPreRender : function()
{
    var poz = Tundra.plugins.meshmoonGeo.coordinates.latLonToWorldPosition(asd, 25.466228);
    asd += 0.0000001;
    ent.component("Placeable").setPosition(poz.x, 150.0, poz.z);
},`

# Code for drawing a line
`var material = new THREE.ShaderMaterial({
        color: 0x0000ff,
        linewidth: 5
    });

var pos1 = Tundra.plugins.meshmoonGeo.coordinates.latLonToWorldPosition(65.013439, 25.466228);
var pos2 = Tundra.plugins.meshmoonGeo.coordinates.latLonToWorldPosition(65.014439, 25.466228);

var geometry = new THREE.Geometry();
    geometry.vertices.push(
        new THREE.Vector3( pos1.x, 150, pos1.z ),
        new THREE.Vector3( pos2.x, 150, pos2.z )
    );

var line = new THREE.Line( geometry, material );
Tundra.renderer.scene.add( line );`