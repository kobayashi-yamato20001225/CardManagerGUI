import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.*;

public class CardManagerGUI {
    private final java.util.List<DuelMastersCard> cards = new ArrayList<>();
    private final JTextField nameField = new JTextField(10);
    private final JComboBox<String> civBox = new JComboBox<>(new String[]{"自然", "火", "水", "闇", "光", "無色"});
    private final JTextField typeField = new JTextField(10);
    private final JTextField costField = new JTextField(5);
    private final JTextField powerField = new JTextField(5);
    private final JTextField countField = new JTextField(5); // 枚数入力欄
    private final JTextArea displayArea = new JTextArea(15, 30);

    public void createAndShowGUI() {
        JFrame frame = new JFrame("デュエマカード管理");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLayout(new BorderLayout());

        JPanel inputPanel = new JPanel(new GridLayout(8, 2));
        inputPanel.add(new JLabel("カード名:"));
        inputPanel.add(nameField);
        inputPanel.add(new JLabel("文明:"));
        inputPanel.add(civBox);
        inputPanel.add(new JLabel("種類:"));
        inputPanel.add(typeField);
        inputPanel.add(new JLabel("コスト:"));
        inputPanel.add(costField);
        inputPanel.add(new JLabel("パワー:"));
        inputPanel.add(powerField);
        inputPanel.add(new JLabel("枚数:"));
        inputPanel.add(countField);

        JButton addButton = new JButton("追加");
        JButton searchButton = new JButton("検索");
        JButton deleteButton = new JButton("削除");

        inputPanel.add(addButton);
        inputPanel.add(searchButton);
        inputPanel.add(new JLabel(""));
        inputPanel.add(deleteButton);

        frame.add(inputPanel, BorderLayout.NORTH);

        displayArea.setEditable(false);
        frame.add(new JScrollPane(displayArea), BorderLayout.CENTER);

        JButton listButton = new JButton("一覧表示");
        frame.add(listButton, BorderLayout.SOUTH);

        addButton.addActionListener(e -> addCard());
        listButton.addActionListener(e -> showCardList());
        searchButton.addActionListener(e -> searchCard());
        deleteButton.addActionListener(e -> deleteCard());

        countField.setText("1"); // 初期値

        frame.pack();
        frame.setVisible(true);
    }

    private void addCard() {
        String name = nameField.getText().trim();
        String civ = (String) civBox.getSelectedItem();
        String type = typeField.getText().trim();
        int cost = parseNumber(costField.getText());
        int power = parseNumber(powerField.getText());
        int count = parseNumber(countField.getText());

        if (name.isEmpty() || type.isEmpty()) {
            JOptionPane.showMessageDialog(null, "カード名と種類は必須です");
            return;
        }

        if (count <= 0) count = 1;

        for (int i = 0; i < count; i++) {
            cards.add(new DuelMastersCard(name, civ, type, cost, power));
        }

        JOptionPane.showMessageDialog(null, "✅ " + count + "枚のカードを追加しました！");
        clearFields();
    }

    private void showCardList() {
        displayArea.setText("");
        if (cards.isEmpty()) {
            displayArea.setText("⚠️ カードが登録されていません。");
            return;
        }

        Map<DuelMastersCard, Integer> countMap = new LinkedHashMap<>();
        for (DuelMastersCard card : cards) {
            countMap.put(card, countMap.getOrDefault(card, 0) + 1);
        }

        for (Map.Entry<DuelMastersCard, Integer> entry : countMap.entrySet()) {
            DuelMastersCard card = entry.getKey();
            int count = entry.getValue();
            appendColoredText(card.toString() + "\n枚数: *" + count + "\n\n", card.civilization);
        }
    }

    private void searchCard() {
        String name = nameField.getText().trim();
        String civ = (String) civBox.getSelectedItem();
        String type = typeField.getText().trim();
        int cost = parseNumber(costField.getText());
        int power = parseNumber(powerField.getText());

        displayArea.setText("");
        boolean found = false;

        for (DuelMastersCard card : cards) {
            boolean match = true;
            if (!name.isEmpty() && !card.name.equalsIgnoreCase(name)) match = false;
            if (!type.isEmpty() && !card.type.equalsIgnoreCase(type)) match = false;
            if (costField.getText().length() > 0 && card.cost != cost) match = false;
            if (powerField.getText().length() > 0 && card.power != power) match = false;
            if (!civ.equals("無色") && !card.civilization.equals(civ)) match = false;

            if (match) {
                appendColoredText("🔍 見つかりました！\n" + card.toString() + "\n\n", card.civilization);
                found = true;
            }
        }

        if (!found) {
            displayArea.setText("❌ 条件に一致するカードが見つかりませんでした。");
        }
    }

    private void deleteCard() {
        String keyword = nameField.getText().trim();
        if (keyword.isEmpty()) {
            JOptionPane.showMessageDialog(null, "削除するカード名を入力してください");
            return;
        }

        boolean removed = cards.removeIf(card -> card.name.equalsIgnoreCase(keyword));
        if (removed) {
            JOptionPane.showMessageDialog(null, "🗑️ カードを削除しました！");
        } else {
            JOptionPane.showMessageDialog(null, "❌ 該当するカードが見つかりませんでした。");
        }
        clearFields();
    }

    private void appendColoredText(String text, String civ) {
        Color color = switch (civ) {
            case "自然" -> Color.GREEN;
            case "火" -> Color.RED;
            case "水" -> Color.BLUE;
            case "闇" -> new Color(128, 0, 128);
            case "光" -> Color.ORANGE;
            case "無色" -> Color.GRAY;
            default -> Color.BLACK;
        };
        displayArea.setForeground(color);
        displayArea.append(text);
    }

    private void clearFields() {
        nameField.setText("");
        typeField.setText("");
        costField.setText("");
        powerField.setText("");
        countField.setText("1");
    }

    private int parseNumber(String input) {
        input = input.replaceAll("０", "0")
                     .replaceAll("１", "1")
                     .replaceAll("２", "2")
                     .replaceAll("３", "3")
                     .replaceAll("４", "4")
                     .replaceAll("５", "5")
                     .replaceAll("６", "6")
                     .replaceAll("７", "7")
                     .replaceAll("８", "8")
                     .replaceAll("９", "9");

        String digits = input.replaceAll("[^0-9]", "");
        return digits.isEmpty() ? 0 : Integer.parseInt(digits);
    }
}
