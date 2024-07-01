# Image Generator in Augmentator dokumentacija

Zbirka programov za generacijo in augmentacijo slik. Omogoča generiranje slik okolja z znaki in ob tem jih tudi shranjuje v format ki je primeren za učenje YOLOv8 modela. Dovoljuju tudi generacijo slik za učenje Keras modelov.

## Labeler
Podprogram ki shrani vse slike in njihove anotacije v formati, ki se lahko uporabi za učenje YOLOv8 modela

### create_dir
Funkcija za kreiranje direktorijev.

Parametri:
- ```path```: pot do direktorija, ki ga želimo ustvariti.

Ob pojavu napake jo izpiše.

```python
def create_dir(path):
    try:
        if not os.path.exists(path):
            os.makedirs(path)
    except OSError:
        print ('Error: Creating directory. ' +  path)
```

### save_labels
Funkcija shrane podatke o sliki, pozicije objektov na sliki in njihove klasifikacije v YOLOv8 primernem formatu. Shrane jih v txt format.

Parametri:
- ```save_dir```: Direktorij v katerega se bo anotacija shranila.
- ```img_name```: Ime ,ki ga bo imela slika ko bo shranjena.
- ```x_centers_array, y_centers_array```: xy pozicija objekta na sliki.
- ```widths, heigths```: Velikost objekta na sliki v pikslih.
- ```tag```: Klasifikacija objekta na sliki.

```python
def save_labels(save_dir, img_name, x_centers_array, y_centers_array, widths, heigths, tag):
    file = open(os.path.join(save_dir, f"labels/{img_name}.txt"), "w")
    for i in range(len(x_centers_array)):
        file.write(f"{LABELS[tag[i].replace("\\", "/").split("/")[-1]]} {x_centers_array[i]} {y_centers_array[i]} {widths[i]} {heigths[i]}")
        if i != len(x_centers_array)-1: file.write(f"\n")
    file.close()
```

### create_dataset
Funkcija ustvari vse potrebne direktorije za treniranje YOLOv8 modela, in nato vse slike in njihove anotacije shrane v te mape v razmerju 2:2:6.

Parametri:
- ```images```: Seznam vseh generiranih slik.
- ```xy_pos```: Seznam seznamov, ki vsebuje xy pozicije vseh objektov na slikah.
- ```width_height```: Seznam seznamov, ki vsebuje velikosti vseh objektov na slikah.
- ```tags```: Seznam seznamov vseh klasifikacij objektov na slikah.

```python
def create_dataset(images, xy_pos, width_height, tags):
    create_dir(os.path.join(TRAIN_DIR, IMAGE_DIR))
    create_dir(os.path.join(TRAIN_DIR, LABEL_DIR))
    create_dir(os.path.join(VALIDATION_DIR, IMAGE_DIR))
    create_dir(os.path.join(VALIDATION_DIR, LABEL_DIR))
    create_dir(os.path.join(TEST_DIR, IMAGE_DIR))
    create_dir(os.path.join(TEST_DIR, LABEL_DIR))

    time_now = time.time()
    save_dir = ""
    for i in range(len(images)):
        rand_save = random.randint(1, 10)
        if rand_save == 1 or rand_save == 3:
            save_dir = TEST_DIR
        elif rand_save == 2 or rand_save == 4:
            save_dir = VALIDATION_DIR
        else:
            save_dir = TRAIN_DIR

        img_name = f"{str(time_now).replace(".", "_")}_{i}.jpg"

        if len(images[i].shape) == 3 and images[i].shape[2] == 3:
            images[i] = cv2.cvtColor(images[i], cv2.COLOR_RGB2BGR)
        
        image = Image.fromarray(images[i])
        image.save(os.path.join(os.path.join(save_dir, IMAGE_DIR), img_name))

        save_labels(save_dir=save_dir, img_name=img_name.split(".", 1)[0], x_centers_array=xy_pos[i][:,0]/images[i].shape[1], y_centers_array=xy_pos[i][:,1]/images[i].shape[0], widths=width_height[i][:,0]/images[i].shape[1], heigths=width_height[i][:,1]/images[i].shape[0], tag=tags[i])
```

## Line detection
Podprogram, ki se uporablja za prepoznavanje zelenih črt na slikah in tudi vrača naključne pozicije na teh črtah.

### detect
Funkcija, ki prepozna zelene črte določene barve na sprejeti sliki. Uporablja se knjižnica numba za efektivnejše prepoznavanje.

Parametri:
- ```image```: 3d ndarray ki predstavlja sliko.

Vrača:
- ```line_coords```: xy pozicije za vsako črto na sliki.

```python
@njit
def detect(image):
    width = image.shape[1]
    line_coords = []

    for i in range(122, width-122):
        end_col = i + 1
        slice_image = image[:, i:end_col]

        in_range = False
        for j in range(len(slice_image)):
            pixel = slice_image[j][0]
            if (pixel[0] < 60) and (pixel[1] > 200) and (pixel[2] < 60):
                if not in_range:
                    line_coords.append(np.array([i,j]))
                    in_range = True
            else:
                in_range = False
                
    return line_coords
```

### load_image
Funkcija ki naloži sliko, nad njo kliče funkcijo ```detect``` in prepoznane koordinate črt shrani v globalni spremenjivki ```line_coords```.

Parametri:
- path: Pot do slike.

```python
@njit
def load_image(path = None):
    global line_coords
    if os.path.isfile(path):
        bgr_image = cv2.imread(path)

        if bgr_image is None:
            raise ValueError(f"Failed to load image from path: {path}")
        else:
            img_height, img_width, _ = bgr_image.shape
            image = cv2.cvtColor(bgr_image, cv2.COLOR_BGR2RGB)
            line_coords = detect(image)
    else:
        print(f"{path} is not a valid path.")
```

### get_random_position
Funkcija ki od zaznanih pozicij črt vrne eno pozicijo. Odvisno od parametrov lahko tudi zbriše vse točke okoli izbrane pozicije.

Parametri:
- ```destroy_surroundings```: Če je ```True``` bodo vse točke v okolju odstranjene z seznama.
- ```destruction_radius```: Radij v pikslih v katerem bodo vse točke zbrisane iz seznama.

Vrne:
- ```random_position```: Naključna pozicija v seznamu.

```python
def get_random_position(destroy_surroundings=False, destruction_radius=20):
    global line_coords
    if len(line_coords) == 0:
        return ()

    rand_index = random.randint(0, len(line_coords) - 1)
    random_position = tuple(line_coords[rand_index])

    if destroy_surroundings:
        to_remove = []
        new_line_coords = []
        for coord in line_coords:
            if np.abs(coord[0] - random_position[0]) > destruction_radius and np.abs(coord[1] - random_position[1]) > destruction_radius:
                new_line_coords.append(coord)
            else:
                to_remove.append(coord)

        line_coords = np.array(new_line_coords)

    return random_position
```

### get_n_random_positions
Funkcija ki vrne seznam n-tih xy točk. Odvisno od parametrov lahko tudi zbriše vse točke okoli izbranih pozicij.

Parametri:
- ```num_of_points```: Število izbranih točk.
- ```destroy_surroundings```: Če je ```True``` bodo vse točke v okolju odstranjene z seznama.
- ```destruction_radius```: Radij v pikslih v katerem bodo vse točke zbrisane iz seznama.

Vrača:
- ```n_position```: Vrne n naključnih točk.

```python
def get_n_random_positions(num_of_points, destroy_surroundings=False, destruction_radius=20):
    n_position = []
    for _ in range(num_of_points):
        point = get_random_position(destroy_surroundings, destruction_radius)
        if point == ():
            return n_position
        n_position.append(point)
    return n_position
```

## Image Augmentor
Program, ki naključno izbere png znaka in sliko okolja. To sliko nato postavi naključno pozicijo na sliko okolja, pred tem augmentira sliko okolja in znaka posebaj. Nato ko postavi znak na okolje še oba skupaj augmentira. na koncu sliko obreže in jo shrane.

### Augmentation pipelini
Inicializacija pipelinov za augmentacijo slik. Sliki dodajo različne efekte.

```python
aug_pipeline_sign = iaa.Sequential([
        ###   Obstructions
        iaa.Sometimes(0.3, iaa.Cutout(fill_mode="constant", cval=(0, 255), fill_per_channel=(0.3), nb_iterations=(1, 10), size=(0.1, 0.3), squared=False)),

        ###   TRANSFORMATIONS
        iaa.Affine(scale=0.5, cval=cColor, mode="constant"),
        iaa.Sometimes(0.8, iaa.PerspectiveTransform(scale=(0.05, 0.1), keep_size=False, cval=cColor, mode="constant")),
        iaa.Sometimes(0.5, iaa.ShearY((-15, 15), cval=cColor, mode="constant")),
        iaa.Sometimes(0.5, iaa.CropAndPad(percent=(-0.1, 0.1), pad_cval=cColor, pad_mode="constant")),
        iaa.Sometimes(0.5, iaa.Affine(rotate=(-20, 20), cval=cColor, mode="constant")),
        iaa.Sometimes(0.5, iaa.Affine(shear=(-10, 10), cval=cColor, mode="constant")),
        iaa.Sometimes(0.5, iaa.Affine(scale={"x": (1, 1.5), "y": (1, 1.5)}, cval=cColor, mode="constant")),
    ])
```

### crop_image
Funkcija, ki obreže sliko na podano velikost. Za funkcijo se je uporabla numba knjižnica za hitrejše delovanje.

Parametri:
- ```image```: ndarray ki predstavlja sliko.
- ```center```: xy pozicija objekta na sliki.
- ```size```: velikost objekta na sliki.

Vrne:
- ```cropped_image```: Obrezana slika.

```python
@njit
def crop_image(image, center, size):
    center_x, center_y = center
    
    half_width = size[0] // 2
    half_height = size[1] // 2

    if center_x - half_width < 0:
        center_x = half_width
    elif center_x + half_width > image.shape[1]:
        center_x = image.shape[1] - half_width
        
    if center_y - half_height < 0:
        center_y = half_height
    elif center_y + half_height > image.shape[0]:
        center_y = image.shape[0] - half_height
    
    left = center_x - half_width
    upper = center_y - half_height
    right = center_x + half_width
    lower = center_y + half_height
    
    cropped_image = image[upper:lower, left:right]
    
    return cropped_image
```

### add_background
Funkcija, ki združi sliko znaka in ozadje. Ta funkcija tudi uporablja numbo za hitrost.

Parametri:
- ```overlay_image```: ndarray ki predstavlja sliko znaka.
- ```bg_image```: ndarray, ki predstavlja ozadje.
- ```center```: Pozicija sredine slike.
- ```crop```: Če je ```True``` se slika z znakom obreže.

Vrne:
- ```bg_image```: Slika z ozadjem.

```python
@njit
def add_background(overlay_image, bg_image, center, crop = True):
    if crop:
        n = random.randint(144, 200)
        size = (n, n)
        bg_image = crop_image(bg_image, center, size)
        center = (int(bg_image.shape[0]/2), int(bg_image.shape[1]/2))

    overlay_height, overlay_width, _ = overlay_image.shape

    x_offset = center[0] - 62
    y_offset = center[1] - 62

    for y in range(overlay_height):
        for x in range(overlay_width):  
            alpha = overlay_image[y, x, 3] / 255.0
            bg_image[y + y_offset, x + x_offset] = alpha * overlay_image[y, x, 0:3] + (1 - alpha) * bg_image[y + y_offset, x + x_offset]
    return bg_image
```

### augment_images