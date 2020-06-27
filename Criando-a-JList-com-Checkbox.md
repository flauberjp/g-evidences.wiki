O código abaixo foi baseado em [https://learn-java-by-example.com/java/add-checkbox-items-jlist/](https://learn-java-by-example.com/java/add-checkbox-items-jlist/) e mostra como foi feita a listagem e seleção dos projetos git utilizando bibliotecas como JList e JCheckBox.

1. Primeiramente é preciso criar a lista JList colocando o tipo de dados representado pelos diretórios Git obtidos pela varredura feita previamente

`JList<GitDir> list = new JList<GitDir>();
scrollPane.setViewportView(list);`


2. Precisa-se agora criar a classe GitDir citada acima
` 
  public class GitDir {
	  private String path;
	   private boolean isSelected = false;
	 
	   public GitDir(String path) {
	      this.path = path;
	   }
	   
	   public String getPath() {
		   return path;
	   }
	 
	   public boolean isSelected() {
	      return isSelected;
	   }
	 
	   public void setSelected(boolean isSelected) {
	      this.isSelected = isSelected;
	   }
	 
	   public String toString() {
	      return path;
	   }
}
`

3. É preciso também criar uma modelo para o JList que adicionará os objetos GitDir à JList
`private static DefaultListModel<GitDir> listModel = new DefaultListModel();
//Build ListModel containing gitDir's
  public static DefaultListModel<GitDir> buildDefaultListModel() {
	  gitDirList.forEach(gitDir->listModel.addElement(gitDir));
	 
	    return listModel;
	  }
  
  public static DefaultListModel<GitDir> getListModel() {
	    return listModel;
	  }`


4. Agora cria-se uma classe para renderizar o modelo à lista JList
`public class GitDirListRenderer extends JCheckBox implements
ListCellRenderer<GitDir> {
	 
@Override
public Component getListCellRendererComponent(
   JList<? extends GitDir> list, GitDir value,
   int index, boolean isSelected, boolean cellHasFocus) {
setEnabled(list.isEnabled());
setSelected(value.isSelected());
setFont(list.getFont());
setBackground(list.getBackground());
setForeground(list.getForeground());
setText(value.toString());
return this;
}
}`

5. Após isso coloca-se dentro do evento do botão que escolherá a pasta pai dos projetos Git o seguinte código
` //Build the model from previous Git Path using GitDir Class
          Util.buildDefaultListModel();
          
       // Set a JList containing GitDir's
          list.setModel(Util.getListModel());
          
          System.out.println(Util.getListModel()); //
          
       // Use a GitDirListRenderer to renderer list cells
          list.setCellRenderer(new GitDirListRenderer());
          list.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);` 

6. Por fim é preciso criar o evento de click para ativar ou desativar a flag da classe GirDir
` // Add a mouse listener to handle changing selection
    list.addMouseListener(new MouseAdapter() {
       public void mouseClicked(MouseEvent event) {
          JList<GitDir> list =
             (JList<GitDir>) event.getSource();

          // Get index of item clicked
          int index = list.locationToIndex(event.getPoint());
          GitDir item = (GitDir) list.getModel()
                .getElementAt(index);

          // Toggle selected state
          item.setSelected(!item.isSelected());

          // Repaint cell
          list.repaint(list.getCellBounds(index, index));` 

