# Feature Extraction 

Through our Literature Review we could understand the various texture properties of each fabric. 
Based on the key visual identifiers of each fabric we decided to use the following feature extractio techniques:
- Canny Edge Detection
- Local Binary Pattern(LBP)
- Gabor Filters

These techniques were tested in jupyter notebooks and the results visualised to understand features extracted from the images using these techniques. You can check our `laptop_notebooks_branch` and refer to these jupyter notebooks.

The following is the theoretical rationale behind our application of these techniques:

## 1. Cotton

**Key Characteristics**: Softness, smooth texture, commonly a plain weave, tends to be matte.

### Significance of Techniques:

- **Local Binary Patterns (LBP)**: Cotton's smooth and uniform texture lacks significant local intensity variations. Therefore, LBP may not be very effective in capturing distinctive features for cotton. The minimal texture variance means LBP might not provide sufficient discriminative information to distinguish cotton from other smooth fabrics.

- **Gabor Filters**: These filters can be useful in detecting subtle patterns or weaves in cotton fabrics, especially those with more intricate weaves like sateen. Gabor filters capture fine textures at various orientations and scales, aiding in identifying subtle textural differences that are not apparent with other methods.

- **Canny Edge Detection**: Cotton generally lacks sharp edges due to its smooth texture. Canny edge detection may not be effective in highlighting texture features but can be useful for detecting structural elements such as folds, seams, or defects in the fabric.

---

## 2. Corduroy

**Key Characteristics**: Raised wales (ridges) varying in width, with a velvety texture due to the cut pile.

### Significance of Techniques:

- **Local Binary Patterns (LBP)**: While LBP can capture some local intensity variations caused by the ridges, it may not effectively represent the larger-scale ridge patterns characteristic of corduroy. LBP focuses on micro-textures and might miss broader structural features.

- **Gabor Filters**: Highly effective for corduroy, as they can detect the directional ridges due to their sensitivity to specific orientations and frequencies. Gabor filters excel at capturing the repetitive, oriented patterns of the ridges, making them ideal for analyzing corduroy's texture.

- **Canny Edge Detection**: Effective in highlighting the sharp boundaries between the raised ridges (wales) and the base fabric. It helps delineate the structure of the corduroy ridges, making it easier to identify and analyze the fabric's characteristic texture.

---

## 3. Denim

**Key Characteristics**: Diagonal twill weave with visible ridges, typically indigo blue with a white weft, creating a two-tone effect.

### Significance of Techniques:

- **Local Binary Patterns (LBP)**: LBP may not effectively capture denim's larger-scale diagonal twill patterns because it analyzes local pixel neighborhoods without considering global orientation. The structural orientation of the twill weave might be missed, reducing LBP's effectiveness in characterizing denim.

- **Gabor Filters**: Excellent for detecting denim's diagonal twill patterns due to their sensitivity to specific orientations and frequencies. Gabor filters can effectively capture the diagonal textures, aiding in distinguishing different twill variations like right-hand or left-hand twill in denim fabrics.

- **Canny Edge Detection**: Denim's diagonal twill weave does not produce sharp edges but rather gradual intensity changes. Therefore, Canny edge detection may not be as effective in highlighting the weave patterns since it relies on detecting significant intensity gradients.

---

## 4. Linen

**Key Characteristics**: Slubby texture due to natural irregularities in the yarn, slight luster, and a coarse feel.

### Significance of Techniques:

- **Local Binary Patterns (LBP)**: Effective in capturing the uneven texture and slubs unique to linen. LBP detects local variations in intensity caused by the irregularities, helping to characterize linen's distinctive appearance.

- **Gabor Filters**: May be less effective for linen because the irregular slubs disrupt the regular frequency patterns that Gabor filters are designed to detect. Linen's highly irregular texture does not align well with the periodic assumptions of Gabor filters.

- **Canny Edge Detection**: Linen's texture lacks prominent sharp edges, so Canny edge detection may not be very effective in capturing its texture. However, it can still detect structural elements like folds or significant texture discontinuities within the fabric.

---

## 5. Wool

**Key Characteristics**: Crimped fibers providing a fuzzy, insulating texture. Variations include tweed, flannel, and worsted wool, ranging from smooth to coarse textures.

### Significance of Techniques:

- **Local Binary Patterns (LBP)**: Highly effective for capturing wool's fuzzy surface texture, especially in coarse wool fabrics like tweed or boiled wool. LBP excels at detecting micro-texture variations caused by the crimped fibers, making it suitable for analyzing wool's surface characteristics.

- **Gabor Filters**: Useful for detecting distinctive patterns in wool fabrics, such as the diagonal or zigzag patterns in tweed or herringbone weaves. Gabor filters can capture the orientation and frequency of these patterns, aiding in distinguishing between different types of wool fabrics.

- **Canny Edge Detection**: Due to wool's soft and fuzzy nature, edges may not be sharply defined. In patterned wool fabrics, Canny edge detection can help identify significant structural lines, though the edges may appear less distinct compared to rigid fabrics like denim or corduroy.

---

# Overall Significance:

- **Local Binary Patterns (LBP)**: Best suited for capturing micro-textures and local intensity variations in fabrics with irregular or fuzzy textures, such as linen and wool. LBP is less effective for uniform textures like smooth cotton or for capturing large-scale structural patterns like denim's twill weave.

- **Gabor Filters**: Highly effective for detecting textures with specific orientations and frequencies. Ideal for fabrics with regular, directional patterns like corduroy ridges, denim's diagonal twill, and patterned wool weaves. Gabor filters may be less effective on highly irregular textures lacking consistent frequency patterns, such as the slubs in linen.

- **Canny Edge Detection**: Most effective for highlighting sharp boundaries and prominent structural patterns in fabrics with well-defined edges, such as the ridges in corduroy. Less effective for fabrics with smooth or fuzzy textures where sharp intensity gradients are absent, like cotton and wool. It remains useful for detecting structural elements like folds, seams, or significant discontinuities across various fabrics.






