# 3k-boys-
3D modeling AI
import bpy
import re

def clear_scene():
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete(use_global=False)

def create_object(obj_type, color, location=(0,0,0)):
    if obj_type == "cube":
        bpy.ops.mesh.primitive_cube_add(size=2, location=location)
    elif obj_type == "sphere":
        bpy.ops.mesh.primitive_uv_sphere_add(radius=1, location=location)
    elif obj_type == "cylinder":
        bpy.ops.mesh.primitive_cylinder_add(radius=1, depth=2, location=location)
    elif obj_type == "cone":
        bpy.ops.mesh.primitive_cone_add(radius1=1, depth=2, location=location)
    elif obj_type == "torus":
        bpy.ops.mesh.primitive_torus_add(location=location)
    else:
        print(f"Unknown object type: {obj_type}")
        return None
    obj = bpy.context.active_object
    set_object_color(obj, color)
    return obj

def set_object_color(obj, color_name):
    mat = bpy.data.materials.new(name="Material_" + color_name)
    mat.use_nodes = True
    bsdf = mat.node_tree.nodes["Principled BSDF"]
    # Simple color mapping
    colors = {
        "red": (1,0,0,1),
        "green": (0,1,0,1),
        "blue": (0,0,1,1),
        "yellow": (1,1,0,1),
        "purple": (1,0,1,1),
        "white": (1,1,1,1),
        "black": (0,0,0,1),
        "orange": (1,0.5,0,1),
        "gray": (0.5,0.5,0.5,1),
        "pink": (1,0.4,0.7,1),
    }
    color = colors.get(color_name.lower(), (1,1,1,1))
    bsdf.inputs['Base Color'].default_value = color
    obj.data.materials.append(mat)

def add_light():
    bpy.ops.object.light_add(type='SUN', location=(10, 10, 10))

def add_camera():
    bpy.ops.object.camera_add(location=(8, -8, 6))
    cam = bpy.context.active_object
    cam.rotation_euler = (1.1, 0, 0.8)
    bpy.context.scene.camera = cam

def parse_prompt(prompt):
    # Example: "a red sphere on top of a blue cube"
    # Find all "[color] [object]" patterns
    pattern = r'(\w+)\s+(cube|sphere|cylinder|cone|torus)'
    objects = re.findall(pattern, prompt)
    relations = []
    # Find spatial relations
    if "on top of" in prompt:
        relations.append("on_top")
    elif "next to" in prompt:
        relations.append("next_to")
    return objects, relations

def create_scene_from_prompt(prompt):
    clear_scene()
    add_light()
    add_camera()
    objects, relations = parse_prompt(prompt)
    objs_created = []
    base_y = 0
    # Place objects according to relations
    for i, (color, obj_type) in enumerate(objects):
        if i == 0:
            loc = (0,0,0)
        elif relations and relations[0] == "on_top":
            loc = (0,0,2)  # On top, offset z
        elif relations and relations[0] == "next_to":
            loc = (2 * i,0,0)  # Next to, offset x
        else:
            loc = (0, base_y + 2*i, 0)
        obj = create_object(obj_type, color, location=loc)
        objs_created.append(obj)
    print(f"Created objects: {objs_created}")

# Example Usage:
prompt = input("Describe your 3D scene: ")
create_scene_from_prompt(prompt)
